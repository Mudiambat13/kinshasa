# Mise en ligne

## Un seul programme

```sh
brique build --release --allow-fs --allow-net
./build/mon-site 8000
```

Copiez sur le serveur le programme, avec les dossiers `templates`, `static` et `data`.
Construisez-le pour le même système que celui du serveur.

## Avec `https`

Placez devant le site un serveur comme Caddy ou nginx. Sans `https`, les mots de passe
voyagent en clair. Exemple de fichier Caddy, à adapter à votre domaine :

```text
exemple.com {
    reverse_proxy 127.0.0.1:8000
}
```

Ajoutez alors `.behind_proxy()` à l'application. Le serveur placé devant doit transmettre
`Host`, `X-Forwarded-For` et `X-Forwarded-Proto`, et limiter lui-même les demandes.
N'utilisez jamais `.behind_proxy()` sans un tel serveur.

## Sans serveur devant

Kinshasa peut aussi servir le `https` lui-même, avec un certificat et sa clé privée au
format PEM :

```rust
kinshasa::App::new("Mon site").https("certificat.pem", "cle.pem").start(8000);
```

```sh
./build/mon-site 0.0.0.0:443
```

- Les deux fichiers sont lus au démarrage : **redémarrez le site après chaque
  renouvellement** du certificat.
- Les adresses en `http://` ne sont pas redirigées : seul `https://` répond.
- Ouvrir le port 443 peut demander des droits particuliers sur le serveur.
- Gardez la clé privée hors des dossiers publiés, comme `static`.

Ce mode est nouveau. Pour un site exposé à beaucoup de monde, Caddy ou nginx reste le
choix le plus éprouvé.

## Les copies

```sh
./build/mon-site copy copie.db
```

Cela marche pendant que le site tourne. Les images sont copiées dans `copie.db.images`, et les documents dans
`copie.db.documents` (à remettre dans `data/documents`).
Pour revenir à une copie : arrêtez le site, enlevez les fichiers `data/site.db*`, mettez la
copie à la place de `data/site.db` et ses images dans `data/images`.

## Limites

Une seule base SQLite par site.
