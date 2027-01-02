# Models and data

A model says what the site keeps. Its first field is how people recognize a record.

```rust
import kinshasa;
import kinshasa::models;

kinshasa::App::new("My shop")
    .model(models::model("articles", "Articles", [
        models::text("name").labelled("Name"),
        models::number("price").labelled("Price"),
        models::yes_no("in_stock").labelled("In stock"),
    ]))
    .admin()
    .in_english()
    .start(8000);
```

The name of a model has only `a-z`, `0-9` and `_`.

## Fields

| Field | Keeps |
|---|---|
| `text`, `long_text` | text, on one or several lines |
| `number`, `decimal` | a whole or decimal number |
| `yes_no`, `date` | yes or no; a day written `2027-01-31` |
| `choice("state", ["received", "delivered"])` | one text among several |
| `image("photo")` | an [image](images.md) |
| `file("cv")` | a private [document](files.md) |
| `link("category", "categories")` | a record of another model |

`.optional()` allows an empty field, `.unique()` refuses the same value twice,
`.labelled("Price")` changes the name shown.

## Add, read, change, delete

In a page, `request.db()` gives the data:

```rust
let db = request.db();
let article = db.add("articles", { "name": Json::Text("Mango"), "price": Json::Int(500), "in_stock": Json::Bool(true) })?;
let all = db.all("articles")?;
let one = db.find("articles", article.id)?;      // Option
db.change("articles", article.id, { "price": Json::Int(600) })?;
db.remove("articles", article.id)?;
```

A record is read with `text("name")`, `number("price")`, `decimal(..)`, `yes("in_stock")`.
For a template: `article.json()`, or `models::list(all)` for a list.

## Search and count

```rust
let cheap = db.query("articles")
    .equals("in_stock", Json::Bool(true))
    .below("price", Json::Int(1000))
    .sort("name")
    .limit(20)
    .all()?;
let how_many = db.query("articles").holds("name", "mango").count()?;
```

| Method | Keeps |
|---|---|
| `equals`, `differs` | the same value, another one; `Json::Null` is an empty field |
| `below`, `at_most`, `above`, `at_least` | smaller, larger; an earlier or later date |
| `among("state", [..])` | one of these values |
| `holds("name", "man")` | a text containing this one, capitals or not |
| `search("man")` | the same in all fields |
| `sort`, `sort_down`, `limit`, `skip` | the order, and how many |

When sorting, "é" counts as "e" and capitals do not matter.

End with `all()`, `first()`, `count()` or `sum("price")`.

## All or nothing

```rust
db.transaction(|db| -> Result<Unit, String> {
    db.change("articles", 1, { "price": Json::Int(700) })?;
    db.change("articles", 2, { "price": Json::Int(900) })?;
    return Ok();
})?;
```

Inside, use only the `db` you receive, and never `await`.

## When a model changes

At the next start, the database follows the model:

| In the model | In the database |
|---|---|
| a new field | empty in old records |
| `.renamed_from("old_name")` | the field is renamed |
| another type | converted if no value changes; otherwise the site does not start and says why |
| a removed field | stays in the database, not shown |

The data goes in `data/site.db` (SQLite), or in the folder given by `.data_in(..)`. Values are
never mixed with SQL. For a question these methods cannot ask, `db.connection()?` gives the
database to `sqlite_query`.
