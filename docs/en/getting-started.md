# Getting started

## Install

Install [BRIQUE](https://github.com/Mudiambat13/brique#readme) 0.22.0 or later, then:

```sh
stone new my-site
cd my-site
stone add kinshasa
```

## The welcome page

Replace all of `src/main.bq` with:

```rust
import kinshasa;

kinshasa::App::new("My site").in_english().start(8000);
```

```sh
brique run --allow-fs --allow-net
```

Open <http://127.0.0.1:8000>: "Mbote! Your site works."
`--allow-fs` lets the program read and write files, `--allow-net` lets it use the network.

## Your first page

```rust
import kinshasa;

fn home(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::html("<h1>Mbote!</h1>");
}

kinshasa::App::new("My site").get("/", home).start(8000);
```

Stop the site with `Ctrl+C` and start it again: your page has taken the place of the welcome page.

## Laying out a project

When the site grows, follow the
[market example](https://github.com/Mudiambat13/kinshasa/tree/main/exemples/marche):

| File or folder | Holds |
|---|---|
| `src/main.bq` | the routes and the start |
| `src/pages.bq` | the functions of the pages |
| `src/donnees.bq` | the models |
| `templates/` | the HTML templates |
| `static/` | style sheets and other files |
| `data/` | the database and images, made by Kinshasa |

## Choosing the address

```sh
brique run --allow-fs --allow-net -- 9000          # another port
brique run --allow-fs --allow-net -- 0.0.0.0:8000  # seen on the network
```
