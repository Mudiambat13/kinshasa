<img src="docs/fr/logo.svg" alt="Logo Kinshasa" width="96">

# Kinshasa

**Le framework web de [BRIQUE](https://github.com/Mudiambat13/brique).** Décrivez ce que
votre site garde, écrivez vos pages : Kinshasa s'occupe du reste.

**[Documentation](https://mudiambat13.github.io/kinshasa/)** · [English](#in-english)

## Points forts

- **Un site en quelques lignes.** Un seul fichier suffit pour démarrer, et une page
  d'accueil vous dit tout de suite que tout est en place.
- **L'administration est déjà faite.** Décrivez vos données : listes, recherche,
  formulaires, photos, comptes et droits sont prêts, sur téléphone comme sur ordinateur.
- **Des données qui suivent vos idées.** Rien à installer. Ajoutez ou renommez un champ :
  la base s'adapte au démarrage, sans script à écrire.
- **Des questions sans SQL.** Filtrer, chercher, trier, compter, additionner, et des
  changements qui se font tous ou aucun.
- **La sécurité dès la première page.** Mots de passe gardés sous forme d'empreintes, essais
  limités, formulaires d'autres sites refusés, gabarits qui neutralisent le HTML, journal.
- **Des photos légères.** Elles sont réduites à l'arrivée, avec une petite copie pour les
  listes : des pages plus rapides, même sur une connexion lente. Le lieu caché est retiré.
- **Solide.** Une page en erreur ne coupe pas le site, et les autres visiteurs continuent.
- **Facile à mettre en ligne.** Un seul programme, avec vos pages à côté.
- **En français**, et en anglais si vous préférez.

## Votre premier site

```sh
stone new mon-site
cd mon-site
stone add kinshasa
```

Mettez ceci dans `src/main.bq` :

```rust
import kinshasa;

kinshasa::App::new("Mon site").start(8000);
```

```sh
brique run --allow-fs --allow-net    # puis ouvrez http://127.0.0.1:8000
```

La page d'accueil de Kinshasa s'affiche. Écrivez ensuite votre première page, qui prend sa
place :

```rust
import kinshasa;

fn accueil(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::html("<h1>Mbote !</h1>");
}

kinshasa::App::new("Mon site").get("/", accueil).start(8000);
```

```sh
brique run --allow-fs --allow-net    # puis ouvrez http://127.0.0.1:8000
```

Il faut BRIQUE 0.25.0 ou plus récent.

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
| `image("photo")` | une image, montrée dans le panneau |
| `link("categorie", "categories")` | un élément d'un autre modèle |

`.optional()` permet de laisser un champ vide, et `.labelled("Prix")` change le nom affiché.

```rust
let db = request.db();
let article = db.add("articles", { "nom": Json::Text("Mangue"), "prix": Json::Int(500), "en_stock": Json::Bool(true) })?;
let tous = db.all("articles")?;
db.change("articles", article.id, { "prix": Json::Int(600) })?;
db.remove("articles", article.id)?;
```

`.unique()` refuse deux fois la même valeur.

Pour choisir, trier et compter, sans tout lire :

```rust
let pas_chers = db.query("articles")
    .equals("en_stock", Json::Bool(true))
    .below("prix", Json::Int(1000))
    .sort("nom")
    .limit(20)
    .all()?;
let combien = db.query("articles").holds("nom", "mangue").count()?;
```

| Méthode | Garde |
|---|---|
| `equals`, `differs` | la même valeur, une autre ; `Json::Null` est un champ vide |
| `below`, `at_most`, `above`, `at_least` | plus petit, plus grand ; une date plus tôt ou plus tard |
| `among("etat", [..])` | une de ces valeurs |
| `holds("nom", "man")` | un texte qui contient celui-ci, majuscules ou non |
| `search("man")` | la même chose dans tous les champs |
| `sort`, `sort_down`, `limit`, `skip` | l'ordre, et combien |

On finit par `all()`, `first()`, `count()` ou `sum("prix")`.

Des changements qui vont ensemble se font tous, ou aucun :

```rust
db.transaction(|db| -> Result<Unit, String> {
    db.change("articles", 1, { "stock": Json::Int(4) })?;
    db.add("commandes", { "article": Json::Int(1) })?;
    return Ok();
})?;
```

Dedans, utilisez seulement le `db` que la fonction reçoit, et jamais `await`.

Les données vont dans `data/site.db`, un fichier [SQLite](https://sqlite.org). Les valeurs
ne sont jamais mêlées au SQL. Pour une question que ces méthodes ne savent pas poser,
`db.connection()?` donne la base à `sqlite_query`.

### Les images

Avec `models::image("photo").optional()`, le panneau a un bouton pour choisir une photo.
Sa valeur est une adresse, à mettre dans un gabarit :

```html
{% if a.photo %}<img src="{{ a.photo }}" alt="{{ a.nom }}">{% endif %}
```

Une grande photo est réduite à 1600 points de côté, ce qui suffit pour un écran ;
`.images_up_to(3000)` en garde 3000. Chaque image a aussi une petite copie, pour les listes :
`{{ a.photo|small }}` dans un gabarit, `kinshasa::small(adresse)` dans le code. La photo
d'origine n'est pas gardée.

Dans vos propres pages, le formulaire doit avoir `enctype="multipart/form-data"` :

```rust
match request.image("photo") {
    Ok(Some(adresse)) => { db.change("articles", 1, { "photo": Json::Text(adresse) })?; }
    Ok(None) => {}                                  // aucun fichier choisi
    Err(pourquoi) => { return kinshasa::text(pourquoi); }   // pas une image
}
```

Si vous remplacez une image ainsi, `db.forget_image(ancienne)?` efface l'ancienne. Le
panneau le fait tout seul.

Seules les vraies images JPEG, PNG, GIF et WebP sont acceptées. Le lieu et les autres
informations que les téléphones cachent dans les photos ne sont pas gardés. Un formulaire a
10 Mo au plus ; `.uploads(20)` en accepte 20.

Elles sont dans `data/images`. **Toute personne qui a l'adresse d'une image peut la voir** :
n'y mettez pas de document privé.

### Quand un modèle change

Au démarrage suivant, la base suit le modèle, et garde ce qu'elle contient :

| Dans le modèle | Dans la base |
|---|---|
| un champ nouveau | vide dans les anciens éléments |
| `.renamed_from("ancien_nom")` | le champ change de nom |
| un autre type | converti si aucune valeur ne change ; sinon le site ne démarre pas, et dit quel élément pose problème |
| un champ enlevé | reste dans la base, mais ne se voit plus |

Les fichiers de la version 0.1.0 sont repris tout seuls, puis renommés en `.old`.

### Les copies

```sh
brique run --allow-fs --allow-net -- copy copie.db
```

Cela marche aussi pendant que le site tourne. Les images vont à côté, dans
`copie.db.images`, et les documents dans `copie.db.documents`. Pour revenir à une copie, arrêtez le site,
enlevez les fichiers `data/site.db*` et mettez la copie à la place de `data/site.db`, et ses images dans
`data/images`.

### Les gabarits

Dans le dossier `templates` :

```html
{% extends "base.html" %}
{% block contenu %}
{% for a in articles %}<p>{{ a.nom }} : {{ a.prix }} FC</p>{% else %}<p>Rien.</p>{% endfor %}
{% endblock %}
```

Il y a aussi `{% if %}`, `{% include %}` et les filtres `|length`, `|upper`, `|lower`, `|small`. Ce
qui est écrit par `{{ }}` ne peut pas devenir du HTML, sauf avec `|safe`.

### Un vrai site

[`exemples/marche`](exemples/marche) est un marché avec des articles, des commandes et son
panneau. Pour en faire un seul programme, sans rien installer sur le serveur :

```sh
brique build --release --allow-fs --allow-net
./build/marche 0.0.0.0:8000
```

Gardez à côté les dossiers `templates`, `static` et `data`.

## Fichiers, export et API

- `models::file("cv")` : un document privé (PDF, Word, Excel…), envoyé par le panneau.
- Sous chaque liste du panneau : l'export CSV pour Excel.
- Double authentification pour le panneau, au choix de chaque personne.
- `.api("articles", ["nom", "prix"])` : ces champs, lisibles par **tout le monde** en JSON.

Voir la [documentation](https://mudiambat13.github.io/kinshasa/fichiers/).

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
- **Sur Internet, servez le site en `https`** : sans lui, les mots de passe voyagent en
  clair. Soit avec `.https("certificat.pem", "cle.pem")`, soit avec un serveur devant,
  comme Caddy ou nginx ; ajoutez alors `.behind_proxy()`. Ce serveur doit donner
  `Host`, `X-Forwarded-For` et `X-Forwarded-Proto`, et limiter lui-même les demandes.
- **Ne donnez à personne le dossier `data`**, ni ses [copies](#les-copies).

## Limites

- Une seule base par site, avec SQLite : pas de PostgreSQL ni de MySQL.
- Une recherche lit tous les éléments du modèle, et pendant une longue question les autres
  visiteurs attendent.
- Le journal note les actions du panneau, pas celles de vos propres pages.
- Les images animées gardent leur taille, et celles
  envoyées avant la version 0.4.0 aussi.
- Réduire une très grande photo prend 400 Mo de mémoire un instant.
- Personne d'autre n'a encore relu la sécurité de ce framework.

## In English

**The web framework of [BRIQUE](https://github.com/Mudiambat13/brique).**

- **A site in a few lines**, with a welcome page that shows at once that all is in place.
- **The administration is already made**: lists, search, forms, photos, accounts and rights,
  on a phone as on a computer.
- **Data that follows your ideas**: nothing to install, and the database follows your models
  when they change.
- **Queries without SQL**, and changes that are all done or none.
- **Safety from the first page**: fingerprints instead of passwords, limited tries, forms of
  other sites refused, templates that neutralise HTML, a journal.
- **Light photos**, with a small copy for lists, and without the hidden place.
- **Solid**: a page in error does not stop the site.
- **Easy to put online**: one program, with your pages beside it.

[Documentation in English](https://mudiambat13.github.io/kinshasa/en/)

The names in the code are in English; write `.in_english()` to have the panel and the
messages in English too. It needs BRIQUE 0.25.0 or later. The guide above is in French, but
its examples can be read without it.

MIT license.
