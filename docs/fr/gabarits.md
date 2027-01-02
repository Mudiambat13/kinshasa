# Gabarits

Un gabarit est un fichier HTML du dossier `templates` (ou de celui donné par `.templates_in(..)`).

```rust
import kinshasa;

fn accueil(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return request.render("accueil.html", { "titre": Json::Text("Le marché") });
}

kinshasa::App::new("Mon site").get("/", accueil).start(8000);
```

`templates/base.html` :

```html
<!doctype html>
<meta charset="utf-8">
<title>{{ app }}</title>
{% block contenu %}{% endblock %}
```

`templates/accueil.html` :

```html
{% extends "base.html" %}
{% block contenu %}
<h1>{{ titre }}</h1>
{% endblock %}
```

## Ce qu'on peut écrire

| Écrit | Fait |
|---|---|
| `{{ a.nom }}` | écrit une valeur, sans qu'elle puisse devenir du HTML |
| `{% if x %} … {% else %} … {% endif %}` | selon une valeur |
| `{% if not x %}`, `{% if a == b %}`, `{% if a != "non" %}` | le contraire, une comparaison |
| `{% for a in articles %} … {% else %} … {% endfor %}` | chaque élément ; `else` si la liste est vide |
| `{% extends "base.html" %}`, `{% block nom %}` | une mise en page commune |
| `{% include "menu.html" %}` | un autre gabarit |

Les filtres : `|length`, `|upper`, `|lower`, `|small` (petite copie d'une [image](images.md))
et `|safe`, qui écrit le HTML tel quel : jamais avec ce qu'un visiteur a écrit.

Chaque gabarit reçoit aussi `app` (le nom du site), `path` (l'adresse) et `user`
(le nom de la personne connectée, sinon rien).
