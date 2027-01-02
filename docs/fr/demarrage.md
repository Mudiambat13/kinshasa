# Démarrage

## Installer

Installez [BRIQUE](https://github.com/Mudiambat13/brique#readme) 0.20.0 ou plus récent, puis :

```sh
stone new mon-site
cd mon-site
stone add kinshasa
```

## La page d'accueil

Remplacez tout `src/main.bq` par :

```rust
import kinshasa;

kinshasa::App::new("Mon site").start(8000);
```

```sh
brique run --allow-fs --allow-net
```

Ouvrez <http://127.0.0.1:8000> : « Mbote ! Votre site fonctionne. »
`--allow-fs` autorise le programme à lire et écrire des fichiers, `--allow-net` à utiliser le réseau.

## Votre première page

```rust
import kinshasa;

fn accueil(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    return kinshasa::html("<h1>Mbote !</h1>");
}

kinshasa::App::new("Mon site").get("/", accueil).start(8000);
```

Arrêtez le site avec `Ctrl+C` et relancez-le : votre page a pris la place de l'accueil.

## Ranger un projet

Quand le site grandit, suivez l'exemple du
[marché](https://github.com/Mudiambat13/kinshasa/tree/main/exemples/marche) :

| Fichier ou dossier | Contient |
|---|---|
| `src/main.bq` | les routes et le démarrage |
| `src/pages.bq` | les fonctions des pages |
| `src/donnees.bq` | les modèles |
| `templates/` | les gabarits HTML |
| `static/` | les feuilles de style et autres fichiers |
| `data/` | la base et les images, créée par Kinshasa |

## Choisir l'adresse

```sh
brique run --allow-fs --allow-net -- 9000          # autre port
brique run --allow-fs --allow-net -- 0.0.0.0:8000  # visible sur le réseau
```
