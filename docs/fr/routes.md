# Routes et réponses

## Les routes

```rust
import kinshasa;

fn article(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::text("Article {request.number("id")}");
}

fn ville(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::text(request.param("nom"));
}

fn envoyer(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    let nom = request.field("nom");
    return kinshasa::redirect("/villes/{url_encode(nom)}");
}

kinshasa::App::new("Mon site")
    .get("/articles/<int:id>", article)
    .get("/villes/<nom>", ville)
    .post("/contact", envoyer)
    .files("/static", "static")
    .start(8000);
```

| Écrit | Répond à |
|---|---|
| `.get(chemin, fonction)` | une page |
| `.post(chemin, fonction)` | un formulaire |
| `.route("DELETE", chemin, fonction)` | une autre méthode |
| `<nom>` dans un chemin | une partie quelconque, lue par `request.param("nom")` |
| `<int:id>` dans un chemin | un nombre entier, lu par `request.number("id")` |
| `.files(adresse, dossier)` | les fichiers d'un dossier, tels quels |

## La demande

| Écrit | Donne |
|---|---|
| `request.method`, `request.path` | la méthode et l'adresse |
| `request.field("nom")` | un champ de formulaire, `""` s'il manque |
| `request.query["q"]` | ce qui suit `?` (vérifiez avec `contains(request.query, "q")`) |
| `request.headers` | les en-têtes, en minuscules |
| `request.address` | d'où vient le visiteur |
| `request.user` | la personne connectée, ou `None` |
| `request.db()` | les [données](modeles.md) |

## Les réponses

| Écrit | Envoie |
|---|---|
| `kinshasa::html(..)` | une page écrite à la main |
| `kinshasa::text(..)`, `kinshasa::json(..)` | du texte, du JSON |
| `request.render("page.html", {..})` | un [gabarit](gabarits.md) |
| `kinshasa::redirect("/merci")` | vers une autre page |
| `kinshasa::not_found()` | « page introuvable » |

`.with_status(201)` et `.with_header("Nom", "valeur")` modifient une réponse.

!!! warning "Ce que le visiteur a écrit"
    `kinshasa::html` ne protège rien : entourez de `kinshasa::escape(..)` tout ce qui vient
    d'un visiteur, ou utilisez un gabarit.

## Les erreurs

Une page est une fonction qui rend un `Result`. Un `Err`, ou une erreur à l'exécution,
devient une page « erreur 500 » : la raison est écrite dans le terminal et le site continue.
`.debug()` la montre aussi au visiteur, ce qu'il ne faut jamais faire sur un site public.
