# Testing

`app.answer(..)` answers a request without a network. `kinshasa::request` and
`kinshasa::form` make the requests.

`tests/site.bq`:

```rust
import kinshasa;

fn home(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::text("Mbote {request.field("name")}");
}

fn app() -> kinshasa::App {
    return kinshasa::App::new("Test").get("/", home).post("/", home).data_in("tests/tmp");
}

fn test_home() {
    let response = app().answer(kinshasa::request(app(), "GET", "/"));
    assert(response.status == 200);
}

fn test_form() {
    let response = app().answer(kinshasa::form(app(), "/", { "name": "Ada" }));
    assert(response.body == "Mbote Ada");
}
```

```sh
brique test --allow-fs --allow-net
```

Functions whose name starts with `test_` are run. Give tests their own data folder with
`.data_in(..)`, not to touch the real one. For a file in a form:
`request.with_file("photo", path)`.
