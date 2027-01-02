# Going online

## One program

```sh
brique build --release --allow-fs --allow-net
./build/my-site 8000
```

Copy the program to the server, with the `templates`, `static` and `data` folders. Build it
for the same system as the server.

## With `https`

Put a server such as Caddy or nginx in front of the site. Without `https`, passwords travel in
clear. Example Caddy file, to adapt to your domain:

```text
example.com {
    reverse_proxy 127.0.0.1:8000
}
```

Then add `.behind_proxy()` to the application. The server in front must pass `Host`,
`X-Forwarded-For` and `X-Forwarded-Proto`, and limit requests itself. Never use
`.behind_proxy()` without such a server.

## Copies

```sh
./build/my-site copy copy.db
```

This works while the site runs. Images are copied into `copy.db.images`. To go back to a copy:
stop the site, remove the `data/site.db*` files, put the copy in place of `data/site.db` and
its images in `data/images`.

## Limits

One SQLite database per site. Sorting puts capitals before small letters, and "É" after "Z".
