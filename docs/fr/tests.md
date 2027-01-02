# Tester

`app.answer(..)` répond à une demande sans réseau. `kinshasa::request` et `kinshasa::form`
fabriquent les demandes.

`tests/site.bq` :

```rust
import kinshasa;

fn accueil(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::text("Mbote {request.field("nom")}");
}

fn app() -> kinshasa::App {
    return kinshasa::App::new("Test").get("/", accueil).post("/", accueil).data_in("tests/tmp");
}

fn test_accueil() {
    let reponse = app().answer(kinshasa::request(app(), "GET", "/"));
    assert(reponse.status == 200);
}

fn test_formulaire() {
    let reponse = app().answer(kinshasa::form(app(), "/", { "nom": "Ada" }));
    assert(reponse.body == "Mbote Ada");
}
```

```sh
brique test --allow-fs --allow-net
```

Les fonctions dont le nom commence par `test_` sont lancées. Donnez aux tests leur propre
dossier de données avec `.data_in(..)`, pour ne pas toucher aux vraies. Pour un fichier dans
un formulaire : `request.with_file("photo", chemin)`.
