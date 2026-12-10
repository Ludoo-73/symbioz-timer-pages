# QR codes — landing Symbioz Timer

Tous pointent vers `https://ludoo-73.github.io/symbioz-timer-pages/`.

| Fichiers | Correction | Modules | Usage |
|---|---|---|---|
| `symbioz-timer-qr.svg`, `-1128.png`, `-376.png` | Q (~25 %) | 39 | version par défaut : impression, écran, affiche |
| `symbioz-timer-qr-m.svg`, `-m-1032.png`, `-m-344.png` | M (~15 %) | 35 | plus compact, pour un support vraiment petit |

Noir pur sur blanc pur, coins carrés, marge de 4 modules **incluse dans le fichier**.
Ne pas recadrer cette marge : elle sert au lecteur à trouver les bords.
Ne pas poser de logo au centre (ça consomme la correction d'erreur).

Taille minimale d'impression : **30 mm de côté** pour la version Q (35 mm confortable
sur une carte de visite). En dessous, la lecture devient capricieuse.

Générés en local (CoreImage, script Swift hors dépôt) et relus par Vision pour vérifier
le contenu encodé — pas de service tiers.
