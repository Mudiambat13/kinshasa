# Administration et comptes

`.admin()` ajoute un panneau à `/admin` pour gérer les éléments de vos modèles.

## Créer l'administrateur

```sh
brique run --allow-fs --allow-net -- admin
```

Le programme demande un nom et un mot de passe d'au moins 8 caractères (il reste visible
pendant la saisie). Lancez ensuite le site et ouvrez `/admin`.

## Ce que fait le panneau

- listes, recherche, formulaires vérifiés, photos et [documents](fichiers.md) ;
- [export CSV](fichiers.md#export-pour-excel) pour Excel ;
- comptes et droits : pour chaque modèle, rien, voir, ou voir et changer ;
- un journal : qui est entré, qui a changé quoi, les essais refusés.

Seul un administrateur gère les comptes.

## Des comptes dans vos pages

```rust
import kinshasa;

fn formulaire(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::html("<form method=\"post\"><input name=\"nom\"><input name=\"passe\" type=\"password\"><button>Entrer</button></form>");
}

fn entrer(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    let ensuite = kinshasa::redirect("/prive")?;
    match request.log_in(request.field("nom"), request.field("passe"), ensuite)? {
        Some(reponse) => { return Ok(reponse); }
        None => { return kinshasa::redirect("/entrer"); }
    }
}

fn prive(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    match request.user {
        Some(personne) => { return kinshasa::text("Bonjour {personne.name}"); }
        None => { return kinshasa::redirect("/entrer"); }
    }
}

kinshasa::App::new("Mon site")
    .get("/entrer", formulaire)
    .post("/entrer", entrer)
    .get("/prive", prive)
    .admin()
    .start(8000);
```

`kinshasa::create_user(app, nom, passe, false)` crée un compte depuis le code, et
`request.log_out(reponse)` fait sortir la personne.

## Double authentification

Chaque personne qui utilise le panneau peut l'activer : ouvrez votre nom en haut, puis
**Double authentification**. Il faut une application comme Google Authenticator ou Aegis ;
il n'y a pas encore de code QR, la clé se recopie (ou s'ouvre depuis le téléphone).

- Un code ne sert qu'une fois, et les codes faux comptent dans la limite des essais.
- L'heure du serveur et celle du téléphone doivent être justes.
- **Téléphone perdu** : sur le serveur, `brique run --allow-fs --allow-net -- no-2fa NOM`.
- Dans vos propres pages de connexion, ajoutez un champ `code` au formulaire.
- Les clés sont dans `data/site.db` : protégez ce dossier et ses copies.
