# Référence

## L'application : `kinshasa::App`

| Méthode | Rôle |
|---|---|
| `App::new(nom)` | une application |
| `get`, `post`, `route` | les [routes](routes.md) |
| `files(adresse, dossier)` | des fichiers tels quels |
| `model(m)`, `admin()` | les [données](modeles.md) et le [panneau](administration.md) |
| `data_in(dossier)` | le dossier des données (`data`) |
| `templates_in(dossier)` | celui des gabarits (`templates`) |
| `in_english()` | panneau et messages en anglais |
| `debug()` | montre la raison des erreurs (jamais en public) |
| `uploads(mo)` | taille d'un formulaire avec fichiers, de 1 à 100 Mo |
| `images_up_to(points)` | côté des images gardées, de 100 à 8000 (1600) |
| `limit(n)` | demandes par minute et par visiteur (600 ; 0 : sans limite) |
| `api(modele, champs)` | ce que [tout le monde peut lire](fichiers.md#api-json) |
| `https(certificat, cle)` | `https` sans serveur devant |
| `behind_proxy()` | un serveur est placé devant |
| `policy(regle)` | la règle `Content-Security-Policy` |
| `database()`, `answer(demande)` | les données ; répondre sans réseau |
| `start(port)` | servir le site |

## La demande : `kinshasa::Request`

`db()`, `param(nom)`, `number(nom)`, `field(nom)`, `image(nom)`, `file(nom)`, `send_file(adresse, nom)`, `render(page, valeurs)`,
`log_in(nom, passe, reponse)`, `log_out(reponse)`, `with_file(champ, chemin)`.

## La réponse : `kinshasa::Response`

`with_status(n)`, `with_header(nom, valeur)`.

## Fonctions

`html`, `text`, `json`, `redirect`, `not_found`, `escape`, `small`, `create_user`,
`request`, `form`.

## Ligne de commande du site

| Après `--` | Fait |
|---|---|
| `8000` ou `0.0.0.0:8000` | choisit le port ou l'adresse |
| `admin` | crée un administrateur |
| `copy FICHIER` | copie les données |
| `no-2fa NOM` | désactive la double authentification d'un compte |
