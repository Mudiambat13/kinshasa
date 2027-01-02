# Reference

## The application: `kinshasa::App`

| Method | Role |
|---|---|
| `App::new(name)` | an application |
| `get`, `post`, `route` | the [routes](routes.md) |
| `files(address, folder)` | files as they are |
| `model(m)`, `admin()` | the [data](models.md) and the [panel](administration.md) |
| `data_in(folder)` | the data folder (`data`) |
| `templates_in(folder)` | the template folder (`templates`) |
| `in_english()` | panel and messages in English |
| `debug()` | shows the reason of errors (never in public) |
| `uploads(mb)` | size of a form with files, 1 to 100 MB |
| `images_up_to(points)` | side of kept images, 100 to 8000 (1600) |
| `limit(n)` | requests per minute and visitor (600; 0: none) |
| `api(model, fields)` | what [everybody can read](files.md#json-api) |
| `https(certificate, key)` | `https` without a server in front |
| `behind_proxy()` | a server is in front |
| `policy(rule)` | the `Content-Security-Policy` rule |
| `database()`, `answer(request)` | the data; answer without a network |
| `start(port)` | serve the site |

## The request: `kinshasa::Request`

`db()`, `param(name)`, `number(name)`, `field(name)`, `image(name)`, `file(name)`, `send_file(address, name)`, `render(page, values)`,
`log_in(name, password, response)`, `log_out(response)`, `with_file(field, path)`.

## The response: `kinshasa::Response`

`with_status(n)`, `with_header(name, value)`.

## Functions

`html`, `text`, `json`, `redirect`, `not_found`, `escape`, `small`, `create_user`,
`request`, `form`.

## Command line of the site

| After `--` | Does |
|---|---|
| `8000` or `0.0.0.0:8000` | chooses the port or address |
| `admin` | creates an administrator |
| `copy FILE` | copies the data |
| `no-2fa NAME` | turns off the two factors of an account |
