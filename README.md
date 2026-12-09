# Opération Flocon

App surprise du road trip (8 → 21 décembre 2026), jouée comme un championnat Lana contre Théo.

- **Aujourd'hui** : prochain trajet, case du jour, manche du jour, score du championnat
- **Calendrier** : une case par jour, un défi, une photo du jour
- **Manche 1, Berlin** : bingo 1v1 avec cases rares et cases duel à voler
- **Manche 2, Wrocław** (1 jour) : chasse aux nains, chaque nain compte pour celui qui le voit
- **Manche 3, Cracovie** : devine la note de l'autre
- **Manche 4, Jasná** : duel de ski et cartes du télésiège
- **Prague** : jeu de piste
- **Vienne** : récap façon Wrapped, champion et gage final

En ligne : https://operation-flocon.onrender.com

## Installer sur le téléphone

- **iPhone** : ouvrir le lien dans Safari → Partager → « Sur l'écran d'accueil ».
- **Android** : bouton « Installer l'app » dans la page Aujourd'hui, ou menu ⋮ → « Installer l'application ».

L'app marche hors ligne (service worker) et se met à jour toute seule dès qu'il y a du réseau.

## Synchro entre les deux téléphones

Les parties (bingo, nains, devine la note, ski, calendrier, photos) sont partagées en direct via Supabase (projet `operation-flocon`, table `flocon_kv`). Chaque joueur écrit dans ses propres clés, donc deux téléphones ne s'écrasent jamais. Hors ligne, les changements attendent et partent dès que le réseau revient.
