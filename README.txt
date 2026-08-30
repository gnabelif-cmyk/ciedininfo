CIEDIN 2.0 — version améliorée
================================
Fichier principal : index.html

Améliorations :
- nouvelle mise en valeur du Sommet Constitutif du 12 septembre 2026
- navigation enrichie avec Sommet 2026
- menu mobile
- meilleure hiérarchie typographique et boutons
- cartes et statistiques plus modernes
- métadonnées SEO / partage social
- responsive mobile renforcé

Déploiement Netlify :
1. Remplacez l'ancien index.html par celui-ci dans le dépôt.
2. Commit/push vers GitHub.
3. Netlify redéploiera le site si le dépôt est connecté.

Sécurité :
L'espace Administration/RH du fichier d'origine utilise un code d'accès côté navigateur.
Ce mécanisme n'est pas adapté à une vraie administration sécurisée. Il faudra le remplacer
par une authentification serveur (Netlify Identity, Supabase/Auth0/Clerk, etc.) avant usage
avec de vraies données sensibles.
