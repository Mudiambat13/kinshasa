# Templates

A template is an HTML file of the `templates` folder (or the one given by `.templates_in(..)`).

```rust
import kinshasa;

fn home(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return request.render("home.html", { "title": Json::Text("The market") });
}

kinshasa::App::new("My site").get("/", home).start(8000);
```

`templates/base.html`:

```html
<!doctype html>
<meta charset="utf-8">
<title>{{ app }}</title>
{% block content %}{% endblock %}
```

`templates/home.html`:

```html
{% extends "base.html" %}
{% block content %}
<h1>{{ title }}</h1>
{% endblock %}
```

## What can be written

| Written | Does |
|---|---|
| `{{ a.name }}` | writes a value, which cannot become HTML |
| `{% if x %} … {% else %} … {% endif %}` | depending on a value |
| `{% if not x %}`, `{% if a == b %}`, `{% if a != "no" %}` | the opposite, a comparison |
| `{% for a in articles %} … {% else %} … {% endfor %}` | each item; `else` if the list is empty |
| `{% extends "base.html" %}`, `{% block name %}` | a shared layout |
| `{% include "menu.html" %}` | another template |

Filters: `|length`, `|upper`, `|lower`, `|small` (small copy of an [image](images.md)) and
`|safe`, which writes HTML as it is: never with what a visitor wrote.

Every template also receives `app` (the name of the site), `path` (the address) and `user`
(the name of the person logged in, if any).
