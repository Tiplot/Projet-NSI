# Site du lycée Charles de Foucauld

Projet de site vitrine statique présentant le lycée Charles de Foucauld et le groupe scolaire La Madone. Le site est réalisé en HTML et CSS, sans framework ni étape de compilation.

## Pages

- `Site.html` — page d’accueil : présentation, résultats du baccalauréat et liens vers des partenaires.
- `Presentation.html` — présentation du lycée, des formations, de l’équipe et des portes ouvertes.
- `admission-service.html` — page prévue pour les admissions et les services. Le fichier est actuellement vide ; les liens de navigation qui y pointent n’affichent donc pas encore de contenu.

## Structure du projet

```text
.
├── Site.html
├── Presentation.html
├── admission-service.html
├── style.css
├── core.css
├── core-presentation.css
├── Image_logo/       # Images utilisées dans les pages
├── image-footer/     # Logos et images du pied de page
└── font/             # Fichiers de polices
```

- `style.css` contient des styles partagés, notamment la navigation et la mise en page générale.
- `core.css` contient notamment des styles pour les sections de la page d’accueil.
- `core-presentation.css` contient des styles pour la page de présentation.
- Les fichiers HTML référencent les CSS, images et polices avec des chemins relatifs : conserver cette organisation lors de l’ajout ou du déplacement de fichiers.

## Lancer le site en local

Aucune dépendance ni installation n’est nécessaire. Depuis la racine du projet, démarrez un serveur HTTP local :

```bash
python -m http.server 8000
```

Ouvrez ensuite [http://localhost:8000/Site.html](http://localhost:8000/Site.html) dans un navigateur. Pour arrêter le serveur, utilisez `Ctrl+C` dans le terminal.

Il est également possible d’ouvrir `Site.html` directement dans un navigateur, mais le serveur local permet de tester le site dans un environnement HTTP plus proche d’une mise en ligne.

## Dépendances externes

Les feuilles CSS importent des polices Google Fonts. Une connexion Internet est nécessaire pour les charger ; sans connexion, le navigateur utilisera les polices de remplacement définies dans les styles. Les liens vers l’actualité, les partenaires et les ressources externes nécessitent également une connexion Internet.

## Tests

Le projet ne contient actuellement ni configuration de tests automatisés ni commande de compilation. Pour vérifier manuellement une modification, lancez le site en local et contrôlez les pages, les liens, l’affichage et les images dans un navigateur.
