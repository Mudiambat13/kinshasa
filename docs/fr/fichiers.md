# Fichiers, export et API

## Des documents

`models::file("cv")` ajoute un champ pour un PDF, un tableur ou un autre document :

```rust
models::model("candidats", "Candidats", [
    models::text("nom"),
    models::file("cv").optional(),
])
```

Les types acceptés sont `pdf`, `doc`, `docx`, `xls`, `xlsx`, `ppt`, `pptx`, `odt`, `ods`,
`odp`, `txt`, `csv` et `zip`. Un formulaire a 10 Mo au plus ; `.uploads(20)` en accepte 20.

Un document est **privé** : son adresse seule ne donne rien. Le panneau l'envoie aux
personnes qui peuvent voir le modèle.

!!! warning "Le contenu n'est pas analysé"
    Seul le nom du fichier est vérifié, et aucun antivirus ne passe. Un fichier envoyé par
    un inconnu peut être dangereux : ouvrez-le avec la même prudence qu'une pièce jointe.

Dans vos pages, `request.file("cv")?` garde le document et donne son adresse, et
`request.send_file(adresse, "cv.pdf")` l'envoie. **Vérifiez d'abord qui demande** :

```rust
fn telecharger(request: kinshasa::Request) -> Result<kinshasa::Response, String> {
    match request.user {
        Some(personne) => {
            if personne.admin {
                match request.db().find("candidats", request.number("id"))? {
                    Some(candidat) => {
                        return request.send_file(candidat.text("cv"), "cv.pdf");
                    }
                    None => {}
                }
            }
        }
        None => {}
    }
    return kinshasa::not_found();
}
```

## Export pour Excel

Sous chaque liste du panneau, **Exporter en CSV** donne les éléments, ou ceux de la
recherche en cours. Qui peut voir le modèle peut l'exporter, et le journal le note.

Un texte qui commence comme une formule (`=`, `+`, `-`, `@`) reçoit une apostrophe, pour
qu'un tableur ne l'exécute pas.

## API JSON

Rien n'est ouvert par défaut. Nommez le modèle et les champs que **tout le monde** peut lire :

```rust
kinshasa::App::new("Ma boutique")
    .model(models::model("articles", "Articles", [
        models::text("nom"),
        models::number("prix"),
        models::text("fournisseur"),
    ]))
    .api("articles", ["nom", "prix"])
    .start(8000);
```

| Adresse | Donne |
|---|---|
| `/api/articles` | `total`, `page`, `pages` et `items`, 50 par page |
| `/api/articles?page=2` | la page suivante |
| `/api/articles?q=man` | la recherche, dans les champs ouverts seulement |
| `/api/articles/12` | un élément |

L'API ne sert qu'à lire, sans connexion : n'y ouvrez aucune donnée privée. Les documents ne
peuvent pas y être ouverts. Un navigateur n'y accède pas depuis un autre site (pas de CORS) ;
une application mobile, oui.
