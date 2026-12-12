# Cabinet Vétérinaire Batna — site vitrine

Site responsive en HTML/CSS/JavaScript, sans étape de compilation. Il comprend :
- Accueil, présentation, services, contact et demande de rendez-vous.
- Français, arabe (RTL) et anglais.
- Formulaire qui prépare un message WhatsApp.
- Liens Google Maps et premiers éléments SEO locaux.

## Lancer le site
1. Décompressez le dossier.
2. Ouvrez `index.html` dans un navigateur.
3. Pour un test local plus fiable, ouvrez le dossier dans VS Code et utilisez l'extension Live Server.

## Configuration obligatoire avant publication
Ouvrez `config.js` et remplacez :
- `whatsappNumber` par le numéro WhatsApp international sans `+`, espaces ou tirets. Exemple de format : `213XXXXXXXXX`.
- `phoneDisplay` par le numéro affiché.
- `address` par l'adresse exacte.
- `mapsUrl` par le lien Google Maps exact de la clinique.

Modifiez aussi les textes du site si certains services ne sont pas effectivement proposés.

## Publication
Vous pouvez publier les fichiers sur Netlify, Vercel (déploiement statique) ou un hébergement web classique. Pour un domaine personnalisé, achetez un domaine puis reliez ses DNS à l'hébergeur choisi.

## Limites importantes de cette première version
- Le formulaire ouvre WhatsApp : il n'enregistre pas les demandes dans une base de données.
- Il n'y a pas encore de tableau de bord administrateur ni d'authentification. Ne présentez pas cette version comme un système de réservation confirmé.
- Les témoignages et avis réels ne sont pas affichés. N'ajoutez que des avis authentiques avec autorisation.
- Les images sont chargées depuis Unsplash et nécessitent une connexion Internet.
- Le balisage SEO contient uniquement les informations connues. Ajoutez l'adresse et le téléphone exacts avant publication.

## Étape suivante pour une version complète
Pour gérer les demandes, les comptes administrateur, les statuts des rendez-vous et les contenus depuis un tableau de bord, il faudra ajouter un backend sécurisé (par exemple Supabase), une authentification et des règles d'accès RLS. Ne stockez jamais un mot de passe administrateur dans le JavaScript public.
