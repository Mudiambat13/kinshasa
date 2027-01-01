# Kinshasa

Un petit framework web pour [BRIQUE](https://github.com/Mudiambat13/brique) : simple comme
Flask, avec des modèles et un panneau d'administration comme Django.

[English](#in-english)

```rust
import kinshasa;

fn accueil(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::html("<h1>Mbote !</h1>");
}

kinshasa::App::new("Mon site").get("/", accueil).start(8000);
```

```sh
stone new mon-site
cd mon-site
stone add kinshasa
brique run --allow-fs --allow-net
```

Il faut BRIQUE 0.18.0 ou plus récent.

## Le panneau d'administration

Décrivez ce que votre site garde, et le panneau s'occupe du reste : listes, recherche,
formulaires, vérification, comptes.

```rust
import kinshasa;
import kinshasa::models;

kinshasa::App::new("Ma boutique")
    .model(models::model("articles", "Articles", [
        models::text("nom").labelled("Nom"),
        models::number("prix").labelled("Prix (FC)"),
        models::yes_no("en_stock").labelled("En stock"),
    ]))
    .admin()
    .start(8000);
```

```sh
brique run --allow-fs --allow-net -- admin    # crée l'administrateur
brique run --allow-fs --allow-net             # puis ouvrez http://127.0.0.1:8000/admin
```

## Guide

### Les routes

| Écrit | Répond à |
|---|---|
| `.get("/", page)` | une page |
| `.post("/contact", envoyer)` | un formulaire |
| `.get("/articles/<int:id>", article)` | `/articles/12` : `request.number("id")` donne 12 |
| `.get("/villes/<nom>", ville)` | `/villes/Goma` : `request.param("nom")` donne `"Goma"` |
| `.files("/static", "static")` | les fichiers du dossier `static`, images comprises |

Une page est une fonction qui reçoit la demande et donne une réponse. `?` y marche : un
`Err` devient une page « erreur 500 », écrite dans le terminal, et le site continue. Une
erreur à l'exécution aussi.

| Dans la demande | |
|---|---|
| `request.field("nom")` | un champ de formulaire |
| `request.query["q"]` | ce qui suit `?` dans l'adresse |
| `request.user` | la personne connectée, ou `None` |
| `request.db()` | les données |

| Réponses | |
|---|---|
| `kinshasa::html(..)`, `text(..)`, `json(..)` | du HTML, du texte, du JSON |
| `request.render("page.html", {..})` | un gabarit |
| `kinshasa::redirect("/merci")` | aller à une autre page |
| `kinshasa::not_found()` | « page introuvable » |

### Les modèles

| Champ | Garde |
|---|---|
| `text`, `long_text` | du texte, sur une ou plusieurs lignes |
| `number`, `decimal` | un nombre entier, ou à virgule |
| `yes_no`, `date` | oui ou non, un jour |
| `choice("etat", ["reçue", "livrée"])` | un texte parmi plusieurs |
| `link("categorie", "categories")` | un élément d'un autre modèle |

`.optional()` permet de laisser un champ vide, et `.labelled("Prix")` change le nom affiché.

```rust
let db = request.db();
let article = db.add("articles", { "nom": Json::Text("Mangue"), "prix": Json::Int(500), "en_stock": Json::Bool(true) })?;
let tous = db.all("articles")?;
db.change("articles", article.id, { "prix": Json::Int(600) })?;
db.remove("articles", article.id)?;
```

Les données vont dans le dossier `data`, un fichier JSON par modèle. Faites-en des copies.

### Les gabarits

Dans le dossier `templates` :

```html
{% extends "base.html" %}
{% block contenu %}
{% for a in articles %}<p>{{ a.nom }} : {{ a.prix }} FC</p>{% else %}<p>Rien.</p>{% endfor %}
{% endblock %}
```

Il y a aussi `{% if %}`, `{% include %}` et les filtres `|length`, `|upper`, `|lower`. Ce
qui est écrit par `{{ }}` ne peut pas devenir du HTML, sauf avec `|safe`.

### Un vrai site

[`exemples/marche`](exemples/marche) est un marché avec des articles, des commandes et son
panneau. Pour en faire un seul programme, sans rien installer sur le serveur :

```sh
brique build --release --allow-fs --allow-net
./build/marche 0.0.0.0:8000
```

Gardez à côté les dossiers `templates`, `static` et `data`.

## Sécurité

Fait pour vous :

- Les mots de passe et les sessions ne sont gardés que sous forme d'empreintes : lire le
  dossier `data` ne permet pas d'entrer.
- Après 8 mots de passe faux pour un compte, l'adresse qui se trompe attend une minute ; la
  vraie personne peut toujours entrer d'ailleurs.
- Chaque compte a ses droits : rien, voir, ou voir et changer, pour chaque modèle. Seul un
  administrateur gère les comptes.
- Le panneau tient un **journal** : qui est entré, qui a changé quoi, et les essais refusés.
- Un visiteur peut envoyer 600 demandes par minute ; `.limit(100)` en accepte moins.
- Un formulaire envoyé par un autre site est refusé.
- Le navigateur n'exécute aucun script écrit dans une page : mettez les vôtres dans un
  fichier de `static`, ou changez la règle avec `.policy("..")`.

À faire par vous :

- **Protégez ce que vous écrivez sans gabarit.** `{{ nom }}` dans un gabarit est sûr, mais
  pas `kinshasa::html("<p>{nom}</p>")` : écrivez `kinshasa::escape(nom)`.
- **Sur Internet, mettez devant un serveur `https`**, comme Caddy ou nginx : sans lui, les
  mots de passe voyagent en clair. Ajoutez alors `.behind_proxy()`. Ce serveur doit donner
  `Host`, `X-Forwarded-For` et `X-Forwarded-Proto`, et limiter lui-même les demandes.
- **Ne donnez à personne le dossier `data`**, et faites-en des copies.

## Limites

- Les données sont des fichiers : des milliers d'éléments, pas des millions, et un seul
  programme à la fois. Pas encore de SQL.
- Le journal note les actions du panneau, pas celles de vos propres pages.
- Pas encore d'envoi de fichiers par les visiteurs, ni de double authentification.
- Personne d'autre n'a encore relu la sécurité de ce framework.

## In English

A small web framework for [BRIQUE](https://github.com/Mudiambat13/brique): routes as in
Flask, models and an administration panel as in Django. The names in the code are in
English; write `.in_english()` to have the panel and the messages in English too. It needs
BRIQUE 0.18.0.

MIT license.
