# Images

With `models::image("photo").optional()`, the panel has a button to choose a photo. The value
of the field is an address:

```html
{% if a.photo %}<img src="{{ a.photo|small }}" alt="{{ a.name }}">{% endif %}
```

- A large photo is reduced to 1600 points a side; `.images_up_to(3000)` keeps 3000.
- Each image has a small copy for lists: `|small`, or `kinshasa::small(address)`.
- The original photo is not kept.
- Only real JPEG, PNG, GIF and WebP images are accepted.
- The place and other information hidden by phones is removed.
- A form holds at most 10 MB; `.uploads(20)` accepts 20.

## In your own forms

The form needs `enctype="multipart/form-data"`.

```rust
match request.image("photo") {
    Ok(Some(address)) => { db.change("articles", 1, { "photo": Json::Text(address) })?; }
    Ok(None) => {}                                    // no file chosen
    Err(why) => { return kinshasa::text(why); }       // not an image
}
```

`db.forget_image(old)?` deletes a replaced image; the panel does it by itself.

!!! warning "Images are public"
    Anyone who has the address of an image can see it. Do not put private documents there.

## Limits

Animated images keep their size, as do those sent before version 0.4.0. Reducing a very large
photo takes about 400 MB of memory for a moment.
