# Images

Avec `models::image("photo").optional()`, le panneau a un bouton pour choisir une photo.
La valeur du champ est une adresse :

```html
{% if a.photo %}<img src="{{ a.photo|small }}" alt="{{ a.nom }}">{% endif %}
```

- Une grande photo est réduite à 1600 points de côté ; `.images_up_to(3000)` en garde 3000.
- Chaque image a une petite copie, pour les listes : `|small`, ou `kinshasa::small(adresse)`.
- La photo d'origine n'est pas gardée.
- Seules les vraies images JPEG, PNG, GIF et WebP sont acceptées.
- Le lieu et les autres informations cachées par les téléphones sont retirés.
- Un formulaire a 10 Mo au plus ; `.uploads(20)` en accepte 20.

## Dans vos propres formulaires

Le formulaire doit avoir `enctype="multipart/form-data"`.

```rust
match request.image("photo") {
    Ok(Some(adresse)) => { db.change("articles", 1, { "photo": Json::Text(adresse) })?; }
    Ok(None) => {}                                    // aucun fichier choisi
    Err(pourquoi) => { return kinshasa::text(pourquoi); }   // pas une image
}
```

`db.forget_image(ancienne)?` efface une image remplacée ; le panneau le fait tout seul.

!!! warning "Les images sont publiques"
    Toute personne qui a l'adresse d'une image peut la voir. N'y mettez pas de document privé.

## Limites

Les images animées gardent leur taille, comme celles envoyées avant la version 0.4.0.
Réduire une très grande photo prend environ 400 Mo de mémoire un instant.
