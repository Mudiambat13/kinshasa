# Modèles et données

Un modèle dit ce que le site garde. Son premier champ sert à reconnaître un élément.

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

Le nom d'un modèle n'a que `a-z`, `0-9` et `_`.

## Les champs

| Champ | Garde |
|---|---|
| `text`, `long_text` | du texte, sur une ou plusieurs lignes |
| `number`, `decimal` | un nombre entier, ou à virgule |
| `yes_no`, `date` | oui ou non ; un jour écrit `2027-01-31` |
| `choice("etat", ["reçue", "livrée"])` | un texte parmi plusieurs |
| `image("photo")` | une [image](images.md) |
| `file("cv")` | un [document](fichiers.md) privé |
| `link("categorie", "categories")` | un élément d'un autre modèle |

`.optional()` permet un champ vide, `.unique()` refuse deux fois la même valeur,
`.labelled("Prix")` change le nom affiché.

## Ajouter, lire, changer, effacer

Dans une page, `request.db()` donne les données :

```rust
let db = request.db();
let article = db.add("articles", { "nom": Json::Text("Mangue"), "prix": Json::Int(500), "en_stock": Json::Bool(true) })?;
let tous = db.all("articles")?;
let un = db.find("articles", article.id)?;      // Option
db.change("articles", article.id, { "prix": Json::Int(600) })?;
db.remove("articles", article.id)?;
```

Un élément se lit avec `text("nom")`, `number("prix")`, `decimal(..)`, `yes("en_stock")`.
Pour un gabarit : `article.json()`, ou `models::list(tous)` pour une liste.

## Chercher et compter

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

Dans un tri, « é » compte comme « e » et les majuscules ne comptent pas.

On finit par `all()`, `first()`, `count()` ou `sum("prix")`.

## Tout ou rien

```rust
db.transaction(|db| -> Result<Unit, String> {
    db.change("articles", 1, { "prix": Json::Int(700) })?;
    db.change("articles", 2, { "prix": Json::Int(900) })?;
    return Ok();
})?;
```

Dedans, utilisez seulement le `db` reçu, et jamais `await`.

## Quand un modèle change

Au démarrage suivant, la base suit le modèle :

| Dans le modèle | Dans la base |
|---|---|
| un champ nouveau | vide dans les anciens éléments |
| `.renamed_from("ancien_nom")` | le champ change de nom |
| un autre type | converti si aucune valeur ne change ; sinon le site ne démarre pas et dit pourquoi |
| un champ enlevé | reste dans la base, sans être montré |

Les données vont dans `data/site.db` (SQLite), ou dans le dossier donné par `.data_in(..)`.
Les valeurs ne sont jamais mêlées au SQL. Pour une question que ces méthodes ne savent pas
poser, `db.connection()?` donne la base à `sqlite_query`.
