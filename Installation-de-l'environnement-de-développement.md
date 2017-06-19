:information_source: Toutes les commandes sont données pour Ubuntu 16.04 à titre d'exemple. Si vous avez une distribution différente, elles peuvent ne pas fonctionner. Dans ce cas, demandez à votre moteur de recherche préféré comment effectuer la tâche décrite.

# Pour installer votre aaaccueil en local :
## Installer votre LNP
```bash
sudo apt-get install nginx
sudo apt-get install php7.0
sudo apt-get install postgresql
```

## Installer quelques outils utiles par la suite
```bash
sudo apt-get install curl
sudo apt-get install composer
sudo apt-get install git
```

## Installer Symfony
```bash
sudo curl -LsS https://symfony.com/installer -o /usr/local/bin/symfony
sudo chmod a+x /usr/local/bin/symfony
```

## Installer un des utilitaires de PHP nécessaire à Symfony
```bash
sudo apt-get install php7.0-xml
sudo apt-get install php7.0-pgsql
sudo apt-get install php7.0-intl
```

## Créer votre dossier de dev
```bash
cd ~
mkdir development
cd development
git clone https://github.com/AAAsso/aaaccueil.git
```

## Installer les dépendances
```bash
cd aaaccueil
composer install
```
## Mettre à jour les informations de connexion à la BBD
```bash
nano app/config/parameters.yml
```
### Vous devriez avoir un fichier qui ressemble à ça :
```bash
# This file is auto-generated during the composer install
parameters:
    database_host: 127.0.0.1
    database_port: 5432
    database_name: aaaccueildb
    database_user: postgres
    database_password: 'votre_mot_de_passe'
    mailer_transport: smtp
    mailer_host: 127.0.0.1
    mailer_user: null
    mailer_password: null
    secret: ThisTokenIsNotSoSecretChangeIt
```
## Vérifier que l'installation est OK
```bash
php bin/symfony_requirements
```

## Mettre en route le projet
```bash
php bin/console server:run
```

## Installer une base de données en local
[Installer et configurer correctement sa BDD PostgreSQL](https://github.com/AAAsso/aaaccueil/wiki/Installer-et-configurer-correctement-sa-BDD-postgres)