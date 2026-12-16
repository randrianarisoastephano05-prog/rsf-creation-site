RSF CRÉATION — VERSION FINALE DU SITE

CONTENU
- index.html : site bilingue Malagasy / Français
- assets/rsf-mark.svg : marque RSF intégrée au site
- assets/favicon.svg : icône du site
- assets/taxi-moto-mlg.webp : illustration fournie du jeu

POURQUOI LE BOUTON DE TÉLÉCHARGEMENT N'EST PAS ENCORE ACTIF
L'APK fourni fait environ 82,95 Mo. Cloudflare Pages limite la taille d'un fichier individuel à 25 MiB ; il faut donc héberger l'APK dans Cloudflare R2, puis mettre son URL publique HTTPS dans la constante GAME_DOWNLOAD_URL du fichier index.html. Le bouton démarrera alors directement le téléchargement.

À FAIRE DANS TON COMPTE CLOUDFLARE (ACTION QUI NÉCESSITE TON ACCÈS PERSONNEL)
1. Ouvre R2 Object Storage et crée un bucket nommé rsf-games.
2. Téléverse le fichier Taxi-moto-MLG.apk fourni séparément.
3. Active un domaine public pour le bucket (ou configure un domaine personnalisé).
4. Copie l'URL HTTPS publique exacte du fichier.
5. Dans index.html, remplace ADD_YOUR_R2_PUBLIC_APK_URL_HERE par cette URL, entre guillemets.
6. Dans Workers & Pages > Téléversez vos fichiers statiques, téléverse index.html et le dossier assets, puis déploie.

IMPORTANT
Je ne peux pas me connecter à ton compte Cloudflare ni publier le site ou activer le domaine à ta place. Ces opérations nécessitent une action depuis ton compte. Le site et l'APK sont fournis séparément pour respecter la limite de taille de Cloudflare Pages.
