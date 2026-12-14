# Site du colloque panquébécois des étudiants de l'ISM

## Modifier le site (aucun code)

1. Ouvrir https://app.pagescms.org avec l'invitation reçue par courriel.
2. Choisir une rubrique à gauche, remplir le formulaire, cliquer sur **Save**.
3. Attendre quelques minutes, puis rafraîchir le site.

Le site existe en français (`/fr/`) et en anglais (`/en/`). Les champs marqués
« (anglais) » alimentent la version anglaise ; s'ils sont vides, le texte français
y est affiché.

Ne pas modifier les autres fichiers du dépôt.

## Ajouter une présentation

Pages CMS > **Horaire** > choisir la journée > **Activités** > ajouter une entrée.
Remplir l'heure, le titre, le nom et le résumé. Des entrées avec exactement la
même heure s'affichent côte à côte (séances parallèles). Les entrées s'affichent
dans l'ordre de la liste.

## Chaque année, dans l'ordre

- [ ] Ajouter l'édition qui se termine dans **Éditions passées**
- [ ] **Informations générales** : numéro, année, université, lieu, dates, texte, courriel
- [ ] Vider les liens d'inscription et de résumés, puis mettre les nouveaux
- [ ] Vider les champs des PDF et l'annonce
- [ ] **Horaire**, **Conférenciers**, **Infos pratiques**, **Comité**
- [ ] Inviter les nouveaux responsables et retirer les anciens

Note : « Éditions passées » ne conserve qu'un lien. Pour garder le programme
d'une année, téléverser son PDF et coller son adresse dans le champ Lien.

## Mise en ligne (une seule fois, par la personne qui installe)

1. Créer une organisation GitHub (ex. `colloque-ism`).
2. Y créer un dépôt **public** nommé exactement `NOM-DE-L-ORGANISATION.github.io`.
3. Envoyer le contenu de ce dossier dans la branche `main`, y compris `.pages.yml`.
4. Dépôt > Settings > Pages > Source : *Deploy from a branch*, `main`, `/ (root)`.
5. Sur https://app.pagescms.org, se connecter avec GitHub, autoriser l'application
   pour ce dépôt, puis inviter les éditeurs dans **Collaborators**.

Garder au moins deux propriétaires dans l'organisation GitHub.
