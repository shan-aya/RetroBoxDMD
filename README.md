# RetroBoxDMD - contenu

Contenu lu par le DMD (ESP32-S3, dalle 64x64) : aucun code source ici.

- `gifs/` : pack de GIFs de depart, converti en 64x64 (choix automatique : recadrage central x2 si le contenu est au centre, sinon image entiere sur fond flou)
- `boot_anim/` : animations de demarrage 64x64 (defaut + fetes), `manifest.json` avec sha256
- `widgets/quotes/` : themes de citations (fr, en, es) et fonds
- `widget_assets/` : fonds des widgets (64x64) et sprites des objets flottants
- `web/<hash>/` : paquet de pages web (`pack.bin`) lu par le firmware dont le hash correspond
