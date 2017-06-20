![---](https://img4.hostingpics.net/pics/164364separator.png)
:information_source: Vous trouverez ici la liste des pages de l'application et leurs routes respectives.

# Routes
## Accueil
Page | Route
------------ | -------------
Aaaccueil | `url-base`

## Annonces
Page | Route
------------ | -------------
Toutes les annonces | `url-base/liste-annonces`
Détails d'une annonce | `url-base/annonce/slug-titre-annonce`
Créer | `url-base/annonce/nouveau`
Éditer une annonce | `url-base/annonce/editer/slug-titre-annonce`

## Applications
- Voir toutes les applications
- Détails d'une application
- Créer / éditer une application

## Projets
- Voir tous les projets
- Voter pour le prochain projet
- Voir le projet à venir
- Voir le projet en cours
- Détails d'un projet
- Créer / éditer un projet
*(note : un seul des menus "voter", "à venir" et "en cours" sera affiché à la fois, en fonction de l'état dans lequel l'équipe se trouve -choix développement, conception ou développement en cours-)*

## Monitoring
- Tableau de bord du monitoring
- Une page de monitoring par "monitoring" créé

## Événements
- Voir tous les événements
- Créer / éditer un événement 

## Notifications
Page | Route
------------ | -------------
Voir toutes les notifications | `url-base/notifications`
Créer une notification (/!\ pas d'édition possible) | `url-base/notification/nouveau`
Détails d'une notification | `url-base/notification/slug-de-la-notification`

## Profil utilisateur
- Voir / éditer son profil utilisateur
- Voir / éditer ses préférences