# xorm

The [Xenith](https://github.com/jhayonline/xenith) object relational mapper: your tables as
structs, and queries that the compiler checks. It is asynchronous, and works like
[SeaORM](https://www.sea-ql.org/SeaORM/). It speaks to SQLite, Postgres and MySQL, with drivers
written in Xenith.

```sh
ace grab xorm
```

It needs Xenith 0.8.12 or newer.

```xenith
grab { Database, Table, PrimaryKey, Unique, BelongsTo } from "xorm";

struct User {
    table: Table = "users",
    id: PrimaryKey<i64> = 0,
    email: Unique<string>,
    age: i32
}

async function main() -> i32 {
    let db = await Database::connect("sqlite://shop.db");

    let ama = await User { email: "ama@shop.com", age: 30 }.insert(db);
    let adults = await User::find().filter(User::age.gt(18)).all(db);

    echo("{ama.id} {len(adults)}");
    return 0;
}
```

`User::age.gt("old")` doesn't compile, and neither does a condition on another table.

## Entities

An entity is a struct whose types say what each field is in the table:

| Type | Meaning |
|---|---|
| `Table` | The name of the table. It isn't a part of the row or of its JSON |
| `PrimaryKey<T>` | The key. Several fields can be one together |
| `Unique<T>` | No two rows have the same value |
| `BelongsTo<User>` | The key of a `User`. `Option<BelongsTo<User>>` can be empty |

The values are ordinary ones: `user.id` is an `i64`. A key that is a single whole number and is
0 is new, so the database picks one. With `= 0` in the struct you can leave it out.

A key can belong to another table too, as in a table between two others:

```xenith
struct PostTag {
    table: Table = "post_tags",
    post_id: PrimaryKey<BelongsTo<Post>>,
    tag_id: PrimaryKey<BelongsTo<Tag>>
}
```

| Field | SQLite | Postgres | MySQL |
|---|---|---|---|
| `i32`, `i64` | `INTEGER` | `integer`, `bigint` | `INT`, `BIGINT` |
| `bool` | `BOOLEAN` | `boolean` | `BOOLEAN` |
| `float` | `REAL` | `double precision` | `DOUBLE` |
| `Decimal` | `DECIMAL`, up to 15 digits | `numeric` | `DECIMAL` |
| `Uuid` | `TEXT` | `uuid` | `BINARY(16)` |
| `DateTime` | `TEXT` | `timestamptz`, `timestamp` | `DATETIME(6)` |
| `string`, an `enum` | `TEXT` | `text`, `varchar`, an enum | `TEXT`, `VARCHAR`, `ENUM` |
| a list, map or other struct | `TEXT`, with JSON | `json`, `jsonb` | `JSON` |

[Migrations](#migrations) make the tables, and `ace xorm entities` makes
[entities from tables](#entities-from-a-database) that are there. `db.execute_unprepared("CREATE TABLE ...")` runs SQL as
it is.

## Finding

```xenith
let ama: Option<User> = await User::find_by_id(1).one(db);

let users = await User::find()
    .filter(User::email.contains("shop"))
    .filter(User::age.lt(18).or(User::age.gt(60)))
    .order_by_asc(User::email)
    .limit(10)
    .all(db);
```

- Fields have `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `between`, `is_in`, `is_not_in`, `is_null`,
  `is_not_null`, `contains`, `starts_with`, `ends_with` and `like`.
- Conditions have `and` and `or`, and `not(condition)` turns one around. Several `filter`s all
  have to be true.
- Queries have `order_by_asc`, `order_by_desc`, `limit` and `offset`. `one` gives an `Option`,
  `all` a list and `count` a number.
- `User::find().paginate(db, 50)` has `fetch_page(0)`, `num_pages()` and `num_items()`.
  `fetch_page_and_count(0)` gives all three at once, as `rows`, `num_pages` and `num_items`, and
  only asks the database to count when the rows don't tell.

An `Option` field is compared with an `Option`: `User::nickname.eq(Some("Ama"))`. Whether `like` and
`contains` tell `a` from `A` is up to the database: Postgres does, and SQLite and MySQL don't.

### Some columns

A struct with some of the fields gets only those:

```xenith
struct UserEmail {
    id: i64,
    email: string
}

let emails = await User::find().into_partial_model<UserEmail>().all(db);
```

### Sums and groups

```xenith
struct RoleCount {
    role: string,
    count: i64
}

let roles = await User::find()
    .select_only()
    .column(User::role)
    .column_as(User::id.count(), "count")
    .group_by(User::role)
    .having(User::id.count().gt(5))
    .order_by(User::id.count(), Order::Desc)
    .into_model<RoleCount>()
    .all(db);
```

There are `count`, `count_distinct`, `sum`, `avg`, `min` and `max`. Every field of the struct needs
a column with its name. All but the counts are null if there are no rows, so give them an `Option`.
Without a struct, take tuples or single values:

```xenith
let pairs = await User::find().select_only().column(User::id).column(User::email)
    .into_tuple<tuple<i64, string>>().all(db);
let total = await User::find().select_only().column_as(User::age.sum(), "total")
    .into_tuple<Option<i64>>().one(db);
```

### SQL of your own

A `?` stands for a value in every database. The rows become entities, or any other struct:

```xenith
let adults = await User::find_by_sql("SELECT * FROM users WHERE age > ?", [Value::of(18)]).all(db);
let roles = await find_by_sql<RoleCount>("SELECT role, COUNT(*) AS count FROM users GROUP BY role", []).all(db);

let changed = await db.execute("UPDATE users SET age = age + 1 WHERE id = ?", [Value::of(1)]);
```

Never put a value into the text itself: somebody could write SQL into it.

## Saving

```xenith
let ama = await User { email: "ama@shop.com", age: 30 }.insert(db);
let older = await ama.update().set(User::age, 31).exec(db);
await older.delete(db);

await User::insert_many(users, db);
await User::update_many().set(User::age, 18).filter(User::age.lt(18)).exec(db);
await User::delete_many().filter(User::age.gt(100)).exec(db);
await User::delete_by_id(1).exec(db);
```

`insert` and `update` give the row as the database has it. The others that end with `exec` give
the number of rows. Without a `filter`, `update_many` and `delete_many` are for all rows.

### Upserts

Saves a row, or changes the one that is there already:

```xenith
let same_email = OnConflict::column(User::email);

let ama = await User { email: "ama@shop.com", age: 31 }.upsert(same_email.update_column(User::age), db);
await User::upsert_many(users, same_email.update_all(), db);
await User::upsert_many(users, same_email.do_nothing(), db);
```

Each gives the rows as they are in the database then. The column has to be a key or unique, and
`and_column` adds another if several are that together. MySQL looks at every key of the table, and
not only at the one you name.

## Relations

`BelongsTo` says how tables are connected, so there is nothing to set up:

```xenith
let posts = await ama.find_related<Post>().all(db);
let author = await post.find_related<User>().one(db);

for (pair in await User::find().find_with_related<Post>().all(db)) {
    echo("{pair[0].email} has {len(pair[1])} posts");
}
```

- `find_with_related<Post>()` gives each user with a list of posts, and
  `find_also_related<User>()` each post with an `Option<User>`. Both take two queries, however
  many rows there are.
- `post.find_related_via<Tag, PostTag>()` goes through the table between the two.

## Transactions

```xenith
await db.transaction(async fn(tx: Transaction) -> null {
    let user = await User { email: "esi@shop.com", age: 45 }.insert(tx);
    await Post { user_id: user.id, title: "Hello" }.insert(tx);
});
```

An error inside undoes everything. `db.begin()` gives a transaction too, for you to end with
`commit()` or `rollback()`. A transaction has both too, for a part that may fail without the rest:

```xenith
await tx.transaction(async fn(part: Transaction) -> null {
    await coupon.insert(part);
});
```

In Postgres, an error outside of such a part ends the whole transaction, and `commit()` says so.

## Migrations

A migration is a file with a change to the tables, and how to take it back. They look as in
SeaORM. [ace](https://github.com/jhayonline/ace) makes one and runs it:

```sh
ace xorm generate create_products
ace xorm migrate
```

```xenith
grab { SchemaManager, Table, ColumnDef, ForeignKey, ForeignKeyAction } from "xorm/migration";

enum Products {
    Table,
    Id,
    CategoryId,
    Price
}

enum Categories {
    Table,
    Id
}

export async function up(m: SchemaManager) -> null {
    await m.create_table(
        Table::create()
            .table(Products::Table)
            .if_not_exists()
            .col(ColumnDef::new(Products::Id).uuid().not_null().primary_key())
            .col(ColumnDef::new(Products::CategoryId).big_integer().not_null())
            .col(ColumnDef::new(Products::Price).decimal().not_null())
            .foreign_key(
                ForeignKey::create()
                    .name("fk_products_category")
                    .from(Products::Table, Products::CategoryId)
                    .to(Categories::Table, Categories::Id)
                    .on_delete(ForeignKeyAction::Cascade)
            )
    );
}

export async function down(m: SchemaManager) -> null {
    await m.drop_table(Table::drop().table(Products::Table));
}
```

The names come from the enum: `Products::Table` is `products` and `Products::CategoryId` is
`category_id`.

| Command | What it does |
|---|---|
| `ace xorm migrate`, `ace xorm migrate up [n]` | runs those that haven't run yet, or the next `n` |
| `ace xorm migrate down [n]` | takes back the last one, or the last `n` |
| `ace xorm migrate status` | lists them |
| `ace xorm migrate fresh` | **drops every table with its rows**, and runs all |
| `ace xorm migrate reset`, `ace xorm migrate refresh` | takes back all, and with `refresh` runs them again |

The address comes from `DATABASE_URL`, in the environment or in a file `.env` in the project:
`DATABASE_URL=postgres://ama:secret@localhost/shop`.

- The manager has `create_table`, `alter_table`, `rename_table`, `drop_table`, `truncate_table`,
  `create_index`, `drop_index`, `create_foreign_key`, `drop_foreign_key`, `has_table`, `has_column`
  and `has_index`. `m.get_connection()` is for queries
  and SQL of your own.
- Columns are `uuid`, `string`, `string_len`, `text`, `small_integer`, `integer`, `big_integer`,
  `float`, `double`, `decimal`, `decimal_len`, `boolean`, `date`, `date_time`,
  `timestamp_with_time_zone`, `json` or `json_binary`, and can be `not_null`, `primary_key`, `auto_increment`,
  `unique_key` and have a `default`, such as `Expr::current_timestamp()`.
- A migration that fails leaves nothing behind, except in MySQL, which can't undo changes to tables.
- SQLite can't change a column or the foreign keys of a table that is there.
- MySQL needs the table to drop an index: `Index::drop().name("idx_name").table(Products::Table)`.
- If several servers start at once, each migration still runs once.
- A file that changed after it ran stops `ace xorm migrate up`, because databases would differ. Comments
  may change.

A program can run them when it starts. Add `migration = { path = "migration" }` to its
dependencies:

```xenith
grab { Migrator } from "xorm/migration";
grab { migrations } from "migration";

await Migrator::up(db, migrations(), None);
```

## Entities from a database

```sh
ace xorm entities
```

This reads the tables of the database in `DATABASE_URL` and writes a struct for each into
`src/entities.xen`, with its keys, unique columns, relations and enums. Another file can come after
it: `ace xorm entities src/tables.xen`. It writes over what it wrote before, and never over a
file of yours. A comment says which columns and tables it left out, and why.

## Connections

| Address | Database |
|---|---|
| `sqlite://shop.db` | a file |
| `sqlite::memory:` | gone when the program ends |
| `postgres://user:password@host:5432/shop` | Postgres |
| `mysql://user:password@host:3306/shop` | MySQL or MariaDB |

A password with a sign such as `@` or `/` has it as `%40` or `%2F`.

A connection to a server uses TLS if the server has it. For a server that isn't on the same
machine, ask for more:

| Postgres | MySQL | Meaning |
|---|---|---|
| `?sslmode=disable` | `?ssl-mode=DISABLED` | no TLS |
| `?sslmode=prefer` | `?ssl-mode=PREFERRED` | TLS if there is any. The usual one |
| `?sslmode=require` | `?ssl-mode=REQUIRED` | TLS, without a look at who answers |
| `?sslmode=verify-full` | `?ssl-mode=VERIFY_IDENTITY` | TLS, and a certificate for this host |

`&sslrootcert=ca.pem`, or `&ssl-ca=ca.pem`, names a file with the certificates to trust. Without it,
those of the system count.

A `Database` is a pool, so give the same one to all tasks. `Database::connect_with` takes options:

```xenith
let db = await Database::connect_with(ConnectOptions {
    url: "sqlite://shop.db",
    max_connections: 20
});
```

With `workers`, connect after it. What goes wrong is raised as an error with the message of
the database, such as `UNIQUE constraint failed: users.email`. `db.get_database_backend()` says which
of the three it is.

## Tests

```sh
cd tests
xenith run
XORM_TEST_URL=postgres://ama:secret@localhost/empty xenith run   # drops everything in it
```
