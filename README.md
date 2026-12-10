# DJINGAREY ÉCONOMIE — PWA prototype 0.2

Cette version est un prototype web installable, conçu pour être utilisé depuis un téléphone Android.

## Fonctions présentes
- Accueil et navigation mobile
- Fiches de départ sur Adam Smith, Keynes, Frisch et Tinbergen
- Créateur d'affiche simple avec signature modifiable et export SVG
- Calculateur de taux de variation
- Petit quiz sur l'inflation
- Générateur de légende TikTok modèle
- Favoris enregistrés localement sur l'appareil
- Manifest et service worker pour l'installation / cache hors ligne

## Installation depuis un téléphone
1. Décompresser le ZIP avec un gestionnaire de fichiers.
2. Pour que l'installation PWA fonctionne, publier le dossier sur un hébergement HTTPS (par exemple GitHub Pages ou Netlify).
3. Ouvrir l'adresse HTTPS dans Chrome sur Android.
4. Menu Chrome (⋮) > Installer l'application ou Ajouter à l'écran d'accueil.

Ouvrir directement index.html depuis les fichiers permet de tester l'interface, mais le mode PWA et le cache hors ligne nécessitent un hébergement HTTPS.

## Limites
Ce prototype ne contient pas encore de génération d'images par IA, de chatbot connecté, de comptes publics, de synchronisation cloud ni de données économiques en temps réel. Ces fonctions demandent des services backend/API, une gestion sécurisée des clés et parfois un budget.
