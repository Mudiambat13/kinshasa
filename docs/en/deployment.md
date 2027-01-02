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

## Without a server in front

Kinshasa can also serve `https` itself, with a certificate and its private key in PEM:

```rust
kinshasa::App::new("My site").https("certificate.pem", "key.pem").start(8000);
```

```sh
./build/my-site 0.0.0.0:443
```

- Both files are read when the site starts: **start the site again after each renewal** of
  the certificate.
- Addresses in `http://` are not redirected: only `https://` answers.
- Opening port 443 may need particular rights on the server.
- Keep the private key out of the published folders, such as `static`.

This mode is new. For a site open to many people, Caddy or nginx remains the better tried
choice.

## Copies

```sh
./build/my-site copy copy.db
```

This works while the site runs. Images are copied into `copy.db.images`, and documents into `copy.db.documents` (to put back in
`data/documents`). To go back to a copy:
stop the site, remove the `data/site.db*` files, put the copy in place of `data/site.db` and
its images in `data/images`.

## Limits

One SQLite database per site.
