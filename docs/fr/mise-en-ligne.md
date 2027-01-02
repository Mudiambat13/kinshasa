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

## Les copies

```sh
./build/mon-site copy copie.db
```

Cela marche pendant que le site tourne. Les images sont copiées dans `copie.db.images`.
Pour revenir à une copie : arrêtez le site, enlevez les fichiers `data/site.db*`, mettez la
copie à la place de `data/site.db` et ses images dans `data/images`.

## Limites

Une seule base SQLite par site. Un tri met les majuscules avant les minuscules, et « É »
après « Z ».
