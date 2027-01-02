# Administration and accounts

`.admin()` adds a panel at `/admin` to manage the records of your models.

## Create the administrator

```sh
brique run --allow-fs --allow-net -- admin
```

The program asks for a name and a password of at least 8 characters (visible while typed).
Then start the site and open `/admin`.

## What the panel does

- lists, search, checked forms, photos;
- accounts and rights: for each model, nothing, see, or see and change;
- a journal: who entered, who changed what, refused tries.

Only an administrator manages accounts.

## Accounts in your own pages

```rust
import kinshasa;

fn form(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::html("<form method=\"post\"><input name=\"name\"><input name=\"password\" type=\"password\"><button>Enter</button></form>");
}

fn enter(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    let then = kinshasa::redirect("/private")?;
    match request.log_in(request.field("name"), request.field("password"), then)? {
        Some(response) => { return Ok(response); }
        None => { return kinshasa::redirect("/enter"); }
    }
}

fn private(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    match request.user {
        Some(person) => { return kinshasa::text("Hello {person.name}"); }
        None => { return kinshasa::redirect("/enter"); }
    }
}

kinshasa::App::new("My site")
    .get("/enter", form)
    .post("/enter", enter)
    .get("/private", private)
    .admin()
    .start(8000);
```

`kinshasa::create_user(app, name, password, false)` creates an account from code, and
`request.log_out(response)` logs the person out.

The panel also keeps [documents](files.md) and exports each list to [CSV](files.md#export-for-excel).

## Two-factor authentication

Each person who uses the panel can turn it on: open your name at the top, then
**Two-factor authentication**. It needs an application such as Google Authenticator or
Aegis; there is no QR code yet, the key is copied (or opened from the phone).

- A code serves once, and wrong codes count in the limit of tries.
- The clocks of the server and of the phone must be right.
- **Lost phone**: on the server, `brique run --allow-fs --allow-net -- no-2fa NAME`.
- In your own login pages, add a `code` field to the form.
- The keys are in `data/site.db`: protect that folder and its copies.
