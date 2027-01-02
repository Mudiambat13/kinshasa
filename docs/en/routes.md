# Routes and responses

## Routes

```rust
import kinshasa;

fn article(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::text("Article {request.number("id")}");
}

fn town(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::text(request.param("name"));
}

fn send(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    let name = request.field("name");
    return kinshasa::redirect("/towns/{url_encode(name)}");
}

kinshasa::App::new("My site")
    .get("/articles/<int:id>", article)
    .get("/towns/<name>", town)
    .post("/contact", send)
    .files("/static", "static")
    .start(8000);
```

| Written | Answers |
|---|---|
| `.get(path, function)` | a page |
| `.post(path, function)` | a form |
| `.route("DELETE", path, function)` | another method |
| `<name>` in a path | any part, read with `request.param("name")` |
| `<int:id>` in a path | a whole number, read with `request.number("id")` |
| `.files(address, folder)` | the files of a folder, as they are |

## The request

| Written | Gives |
|---|---|
| `request.method`, `request.path` | the method and address |
| `request.field("name")` | a form field, `""` if missing |
| `request.query["q"]` | what follows `?` (check with `contains(request.query, "q")`) |
| `request.headers` | the headers, in lower case |
| `request.address` | where the visitor is |
| `request.user` | who is logged in, or `None` |
| `request.db()` | the [data](models.md) |

## Responses

| Written | Sends |
|---|---|
| `kinshasa::html(..)` | a page written by hand |
| `kinshasa::text(..)`, `kinshasa::json(..)` | text, JSON |
| `request.render("page.html", {..})` | a [template](templates.md) |
| `kinshasa::redirect("/thanks")` | to another page |
| `kinshasa::not_found()` | "page not found" |

`.with_status(201)` and `.with_header("Name", "value")` change a response.

!!! warning "What a visitor wrote"
    `kinshasa::html` protects nothing: wrap what comes from a visitor in
    `kinshasa::escape(..)`, or use a template.

## Errors

A page is a function that gives a `Result`. An `Err`, or an error while running, becomes an
"error 500" page: the reason is written in the terminal and the site goes on. `.debug()` also
shows it to the visitor, which you must never do on a public site.
