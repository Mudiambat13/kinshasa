# Files, export and API

## Documents

`models::file("cv")` adds a field for a PDF, a spreadsheet or another document:

```rust
models::model("candidates", "Candidates", [
    models::text("name"),
    models::file("cv").optional(),
])
```

The accepted kinds are `pdf`, `doc`, `docx`, `xls`, `xlsx`, `ppt`, `pptx`, `odt`, `ods`,
`odp`, `txt`, `csv` and `zip`. A form has 10 MB at most; `.uploads(20)` accepts 20.

A document is **private**: its address alone gives nothing. The panel sends it to those who
can see the model.

!!! warning "The content is not analysed"
    Only the name of the file is checked, and no antivirus runs. A file sent by a stranger
    can be dangerous: open it with the same care as an attachment.

In your pages, `request.file("cv")?` keeps the document and gives its address, and
`request.send_file(address, "cv.pdf")` sends it. **Check first who is asking**:

```rust
fn download(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    match request.user {
        Some(person) => {
            if person.admin {
                match request.db().find("candidates", request.number("id"))? {
                    Some(candidate) => {
                        return request.send_file(candidate.text("cv"), "cv.pdf");
                    }
                    None => {}
                }
            }
        }
        None => {}
    }
    return kinshasa::not_found();
}
```

## Export for Excel

Under each list of the panel, **Export as CSV** gives the records, or those of the current
search. Who can see the model can export it, and the journal records it.

A text that starts like a formula (`=`, `+`, `-`, `@`) gets an apostrophe, so that a
spreadsheet does not run it.

## JSON API

Nothing is open by default. Name the model and the fields that **everybody** can read:

```rust
kinshasa::App::new("My shop")
    .model(models::model("articles", "Articles", [
        models::text("name"),
        models::number("price"),
        models::text("supplier"),
    ]))
    .api("articles", ["name", "price"])
    .start(8000);
```

| Address | Gives |
|---|---|
| `/api/articles` | `total`, `page`, `pages` and `items`, 50 a page |
| `/api/articles?page=2` | the next page |
| `/api/articles?q=man` | the search, in the open fields only |
| `/api/articles/12` | one record |

The API only reads, without logging in: open no private data there. Documents cannot be
opened in it. A browser cannot reach it from another site (no CORS); a mobile app can.
