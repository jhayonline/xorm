# xorm

The [Xenith](https://github.com/jhayonline/xenith) object relational mapper: your tables as
structs, and queries that the compiler checks. It is asynchronous, and works like
[SeaORM](https://www.sea-ql.org/SeaORM/). It uses SQLite for now.

```sh
ace grab xorm
```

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

| Field | Column in SQLite |
|---|---|
| `i32`, `i64`, `bool` | `INTEGER` |
| `float` | `REAL` |
| `string`, `Uuid`, `DateTime`, an `enum` | `TEXT` |
| `Decimal` | `DECIMAL`, so that it is compared as a number. SQLite keeps 15 digits, and xorm refuses more |
| a list, map or other struct | `TEXT`, with JSON |

[Migrations](#migrations) make the tables. `db.execute_unprepared("CREATE TABLE ...")` runs SQL as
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

An `Option` field is compared with an `Option`: `User::nickname.eq(Some("Ama"))`.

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
`commit()` or `rollback()`.

## Migrations

A migration is a file with a change to the tables, and how to take it back. They look as in
SeaORM. [ace](https://github.com/jhayonline/ace) makes one and runs it:

```sh
ace migrate generate create_products
ace migrate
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
| `ace migrate`, `ace migrate up [n]` | runs those that haven't run yet, or the next `n` |
| `ace migrate down [n]` | takes back the last one, or the last `n` |
| `ace migrate status` | lists them |
| `ace migrate fresh` | **drops every table with its rows**, and runs all |
| `ace migrate reset`, `ace migrate refresh` | takes back all, and with `refresh` runs them again |

The address comes from `DATABASE_URL`, in the environment or in a file `.env` in the project:
`DATABASE_URL=sqlite://shop.db`.

- The manager has `create_table`, `alter_table`, `rename_table`, `drop_table`, `truncate_table`,
  `create_index`, `drop_index`, `has_table` and `has_column`. `m.get_connection()` is for queries
  and SQL of your own.
- Columns are `uuid`, `string`, `string_len`, `text`, `small_integer`, `integer`, `big_integer`,
  `float`, `double`, `decimal`, `decimal_len`, `boolean`, `date`, `date_time`,
  `timestamp_with_time_zone` or `json`, and can be `not_null`, `primary_key`, `auto_increment`,
  `unique_key` and have a `default`, such as `Expr::current_timestamp()`.
- A migration that fails leaves nothing behind.
- If several servers start at once, each migration still runs once.
- A file that changed after it ran stops `ace migrate up`, because databases would differ. Comments
  may change.

A program can run them when it starts. Add `migration = { path = "migration" }` to its
dependencies:

```xenith
grab { Migrator } from "xorm/migration";
grab { migrations } from "migration";

await Migrator::up(db, migrations(), None);
```

## Connections

`sqlite://shop.db` is a file and `sqlite::memory:` is gone when the program ends. A `Database` is
a pool, so give the same one to all tasks. `Database::connect_with` takes options:

```xenith
let db = await Database::connect_with(ConnectOptions {
    url: "sqlite://shop.db",
    max_connections: 20
});
```

With `workers`, connect after it. What goes wrong is raised as an error with the message of
the database, such as `UNIQUE constraint failed: users.email`.
