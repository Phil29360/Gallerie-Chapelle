# Gallerie-Chapelle

Application de gestion du planning d'exposition de la chapelle transformée en galerie
(1er avril → 30 septembre, location du lundi 10 h au dimanche soir).

## Utilisation

Ouvrir simplement **`index.html`** dans un navigateur (double-clic). Aucun serveur ni installation.

## Fonctionnement

- **Choix de la semaine** par numéro (`sem14`) ou par une date de la semaine souhaitée.
- **Fiche artiste** : nom, prénom, mail, téléphone, art, emplacement (Murs ou Centre).
- **Code couleur** :
  - ⚪ libre · 🟢 clair = 1 réservation (en attente d'un 2ᵉ artiste) ·
    🟢 foncé = 2–3 réservations · 🔴 = 4 réservations, semaine complète et fermée.
- **Minimum 2 artistes** par semaine (un aux murs, un au centre), **maximum 4**.
- **Administrateur** (mot de passe initial `admin`, à changer) : modification/suppression
  des réservations, fermeture de semaine, coordonnées affichées aux artistes.
- **Impression** du planning annuel.
- **Sauvegarde/restauration** JSON (réglages administrateur) — à exporter avant un changement de machine.

Les données sont enregistrées dans le navigateur (localStorage) : utilisez le même
navigateur et le même poste, ou passez par l'export/import pour changer de machine.
