## Installer postgres
```bash
sudo apt-get install postgres
```
## Se connecter sur l'utilisateur postgres
```bash
sudo -u postgres psql postgres
```
## Changer le mdp
```bash
\password postgres
```
Entrer Ctrl+D pour retourner sur l'utilisateur courrant
## Créer sa BDD (nommée aaaccueildb pour l'exemple)
```bash
sudo -u postgres createdb aaaccueildb
```
Entrer Ctrl+D pour retourner sur l'utilisateur courrant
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
