# Sécurité

## Fait pour vous

- Les mots de passe et les sessions ne sont gardés que sous forme d'empreintes.
- Après 8 mots de passe faux pour un compte, l'adresse qui se trompe attend une minute.
- Un visiteur peut envoyer 600 demandes par minute ; `.limit(100)` en accepte moins.
- Un formulaire envoyé par un autre site est refusé.
- Les gabarits neutralisent le HTML.
- Le navigateur n'exécute aucun script écrit dans une page : mettez les vôtres dans un
  fichier de `static`, ou changez la règle avec `.policy("..")`.
- Le panneau tient un journal.
- Double authentification, au choix de chaque personne : voir [Administration](administration.md#double-authentification).

## À faire par vous

- Écrire `kinshasa::escape(..)` quand vous composez du HTML sans gabarit.
- Servir le site en `https`, avec `.https(..)` ou un serveur devant : voir [Mise en ligne](mise-en-ligne.md).
- Ne donner à personne le dossier `data` ni ses copies.
- Ne jamais laisser `.debug()` sur un site public.

## Limites connues

- Le journal note les actions du panneau, pas celles de vos pages.
- La sécurité de ce framework n'a pas encore été relue par une autre personne.
