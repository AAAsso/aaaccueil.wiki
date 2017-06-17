:information_source: Toutes les commandes sont données pour Ubuntu 16.04 à titre d'exemple. Si vous avez une distribution différente, elles peuvent ne pas fonctionner. Dans ce cas, demandez à votre moteur de recherche préféré comment effectuer la tâche décrite.

# Pour installer votre aaaccueil en local :
## Installer votre LNPP
```bash
sudo apt-get install nginx
sudo apt-get install postgresql
sudo apt-get install php7.0
```
## Documentation pour installer correctement postgresql
https://help.ubuntu.com/community/PostgreSQL
(Penser à modifier le fichier app/config/parameters.yml ou à renseigner les infos de BDD lors du 
```bash
composer install
```
à réaliser plus tard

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

## Vérifier que l'installation est OK
```bash
php bin/symfony_requirements
```

## Mettre en route le projet
```bash
php bin/console server:run
```