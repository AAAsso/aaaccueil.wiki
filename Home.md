![---](https://img4.hostingpics.net/pics/164364separator.png)
# Welcome to the AAAccueil wiki!

:information_source: Vous trouverez ici toutes les ressources vous aidant à bien travailler sur le projet.

Veuillez vérifier que vous avez bien effectué tous les points de la [mise en place de l'environnement de développement](https://github.com/AAAsso/aaaccueil/wiki#mise-en-place-de-lenvironnement-de-d%C3%A9veloppementtest-en-local) pour pouvoir travailler sur le projet avec nous.

La section [Code](https://github.com/AAAsso/aaaccueil/wiki#code) décrit nos conventions afin d'uniformiser le code au sein de l'application ainsi que les outils développés en interne et comment s'en servir. En cas de question, prenez la bonne habitude de vous y référer en premier lieu :blue_heart:

![---](https://img4.hostingpics.net/pics/164364separator.png)

## Mise en place de l'environnement de développement/test en local
### Installation de l'environnement de développement
[Voir la page](https://github.com/AAAsso/aaaccueil/wiki/Installation-de-l'environnement-de-d%C3%A9veloppement)

### Configuration de votre Serveur de Gestion de Bases de Données
[Voir la page](https://github.com/AAAsso/aaaccueil/wiki/Installer-et-configurer-correctement-sa-BDD-postgres)

### Jeu de données de test
:construction: Work in progress

### Connexion avec votre clé SSH à Github
:construction: Work in progress

### Mise en marche du serveur web local
```bash
cd ~/development/aaaccueil
php bin/console server:run
```

Puis ouvrir http://127.0.0.1:8000 dans votre navigateur.

![---](https://img4.hostingpics.net/pics/164364separator.png)

:information_source: Vous pouvez à tout moment rajouter des idées au [backlog du projet](https://docs.google.com/spreadsheets/d/1yCjzkPRdIfN8PVbeURTcSsptySYbg99LmE7mK8ERWXc).

## Procédure de développement
### Mise en place du sprint
- On créer sur Github une Milestone et un Projet pour la version de l'AAAccueil.
- On vote pour les features en leur donnant une note de 0 à 10 calculée en faisant la moyenne des notes données par les gens (de 0 à 10 également) sur le backlog.
- On estime la difficulté des features les plus populaires (`Easy money`, `Relativement ok`, `Relou.rar` ou `щ（ﾟДﾟщ）`) sur le backlog.
- En fonction de la durée voulue pour le sprint et de la difficulté des features, on en choisit un certain nombre (parmi les plus populaires).
- Pour chacune d'entre elle, on crée une issue sur Github en lui appliquant le label `i- amélioration` (`i-` pour `interne`).
- On ajoute ces issues à la Milestone du sprint.
- On ajoute ces issues au Projet du sprint dans la colonne `À faire`.
- On annonce sur le Mattermost que c'est parti !

### Développement et tests en local
:construction: Work in progress

### Validation du sprint par les utilisateurs
:construction: Work in progress

### Mise en prod
:construction: Work in progress

![---](https://img4.hostingpics.net/pics/164364separator.png)

## Code
### Conventions
#### Organisation des fichiers
[Voir la page](https://github.com/AAAsso/aaaccueil/wiki/Architecture-des-fichiers)

#### Routes
[Voir la page](https://github.com/AAAsso/aaaccueil/wiki/Routes)

#### Écriture
PHP :construction: Work in progress

JS :construction: Work in progress

CSS :construction: Work in progress

### Outils internes
#### Tableaux
[Voir la page](https://github.com/AAAsso/aaaccueil/wiki/Tableaux)