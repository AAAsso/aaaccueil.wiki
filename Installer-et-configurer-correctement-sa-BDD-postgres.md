![---](https://img4.hostingpics.net/pics/164364separator.png)
# Installer et configurer correctement sa BDD postgres
## Installer postgres
```bash
sudo apt-get install postgresql
```

## Se connecter sur l'utilisateur postgres
```bash
sudo -u postgres psql postgres
```

## Changer le mdp
### ⚠️ Mot de passe à retenir pour la suite ⚠️ 
```bash
\password postgres
```
Entrer Ctrl+D pour retourner sur l'utilisateur courrant

## Créer sa BDD (nommée aaaccueildb pour l'exemple)
```bash
sudo -u postgres createdb aaaccueildb
```
Entrer Ctrl+D pour retourner sur l'utilisateur courant

## Installer l'adminpack
```bash
sudo apt-get install postgresql-contrib
```

## Installer pgadmin3
```bash
sudo apt-get install pgadmin3
```

## Activer l'adminpack
```bash
sudo -u postgres psql
CREATE EXTENSION adminpack;
```
Entrer Ctrl+D pour retourner sur l'utilisateur courant

## Connecter PgAdmin III à la base de données
```bash
pgadmin3
```
Cliquer sur le bouton `Ajouter une connexion à un serveur` :electric_plug: en haut à gauche.

![](https://img15.hostingpics.net/pics/532756Capturedu20170619223131.png)

Dans la fenêtre qui s'ouvre, entrez les informations suivantes :
- **Nom :** Localhost
- **Hôte :** 127.0.0.1
- **Port TCP :** 5432
- **Base maintenance :** postgres
- **Nom utilisateur :** postgres
- **Mot de passe :** le mot de passe créé plus haut
- **Enregistrer le mot de passe :** :ballot_box_with_check: 
- **Couleur :** :purple_heart: 
- **Groupe :** Serveurs

## Éditer la configuration de l'AAAccueil pour le linker à la base de données

```bash
gedit ~/development/aaaccueil/app/config/parameters.yml
```
**Remplacer les valeurs par défaut par :**
```yaml
database_host: 127.0.0.1
database_port: 5432
database_name: aaaccueildb
database_user: postgres
database_password: le_mot_de_passe_défini_plus_haut
```
## Créer deux utilisateurs par défaut dans pgadmin3
```sql
insert into utilisateur (id, pseudo, mail, mdp) values (1, 'azerty', 'azerty@gmail.com', '-+');
insert into utilisateur (id, pseudo, mail, mdp) values (2, 'Parmifèr', 'parmifer@gmail.com', 'coin');
```

## Mettre à jour le schema de la base de données
```bash
cd ~/development/aaaccueil
php bin/console doctrine:schema:update --force
```

![---](https://img4.hostingpics.net/pics/164364separator.png)
# A faire pour mettre à jour sa BDD après un pull
## Mettre à jour le schema de la base de données
```bash
cd ~/development/aaaccueil
php bin/console doctrine:schema:update --force
```