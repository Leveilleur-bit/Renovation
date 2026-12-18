# Rénovation — carnet d'idées

Appli web (PWA) pour collecter idées, photos et liens (Instagram, TikTok, Pinterest…) pour la rénovation de la maison, rangés par pièce, statut et priorité.

- Appli : ce dépôt, publié avec GitHub Pages → https://leveilleur-bit.github.io/Renovation/
- Données : dépôt privé `Renovation-donnees` (`data.json` + dossier `photos/`)

## Mise en route
1. Rendre ce dépôt public (Settings → General → Danger Zone → Change visibility) — GitHub Pages gratuit l'exige. Les données restent dans le dépôt privé.
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Créer un token « fine-grained » limité à `Renovation-donnees`, permission **Contents : Read and write**.
4. Ouvrir l'appli sur chaque téléphone, Réglages → prénom + token.
5. Installer : Android (Chrome) menu ⋮ → Ajouter à l'écran d'accueil ; iPhone (Safari) Partager → Sur l'écran d'accueil.

## Ajouter depuis Instagram / TikTok / Pinterest
- Android : une fois l'appli installée, elle apparaît dans le menu Partager ; tout ce qui est partagé arrive dans le Vrac.
- iPhone : « Copier le lien » puis le coller dans une nouvelle idée.

## Mise à jour
Après modification de `index.html`, incrémenter `CACHE` dans `sw.js`.

## Format des données (`Renovation-donnees/data.json`)
Fusion par élément : la version au `updatedAt` (ms) le plus récent gagne. Toute modification doit augmenter `updatedAt`. Une suppression = `{id, deleted:true, updatedAt}`.

- `rooms[]` : `id, name, order, updatedAt, deleted?`
- `ideas[]` : `id, title, note, room (id de pièce), status (idee|etudier|valide|encours|fait|abandon), priority (1|2|3), budget (€ prévu), cost (€ dépensé), links[], photos[], by, createdAt, updatedAt`
- `posts[]` : `id, title, platform (instagram|tiktok|pinterest|youtube|autre), format, status (aidee|atourner|amonter|programme|publie), date (AAAA-MM-JJ), caption, ideaIds[], photos[{id,w,h}], url, stats{vues,likes,comms,partages,enreg,abos}, by, createdAt, updatedAt`
- `journal[]` : `id, date (AAAA-MM-JJ), room, text, photos[], ideaId, by, createdAt, updatedAt`
- `inbox[]` : `id, text, links[], photos[], by, createdAt, updatedAt` — onglet Vrac (à ranger ; une fois rangé → tombstone)
- `bilans[]` : `id, date, title, text, updatedAt` — bilan hebdomadaire écrit par Claude, affiché en haut du Journal
- `follows[]` : `id, name, platform (… |site), url, rooms[], note, fav, lastSeen (AAAA-MM-JJ), by, createdAt, updatedAt`
- Médias : chaque média peut avoir `stage` (avant|pendant|apres). Photo `{id,w,h}` → `photos/<id>.jpg` ; vidéo `{id,type:'video',ext,size,poster,w,h}` → `videos/<id>.<ext>` (+ vignette `photos/<poster>.jpg`). Vidéos limitées à 40 Mo.
