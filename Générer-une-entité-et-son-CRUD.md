# Générer une entité
## Se placer dans le répertoire du projet
```bash
cd ~/development/aaaccueil/
```
## Commencer la génération
```bash
php bin/console generate:doctrine:entity
```
Après avoir lancé la commande, doctrine va vous demander dans quel Bundle vous voulez générer l'entité, ainsi que le nom de l'entité (sous la forme **Bundle:Entite**).
Sauf exception, ça sera toujours dans **AppBundle**.
```bash
AppBundle:NomEntite
```
Doctrine va avoir besoin de la liste des champs et leurs caractéristiques qui vont constituer votre entité.
Certaines caractéristique auront des valeurs par défaut, définies entre [ ].
Par défaut, le champs id sera généré en tant que clef primaire, pas besoin de l'ajouter.
*Exemple, avec le champ "pseudo" qui est une chaîne de caractères obligatoire et unique :*

```bash
field: pseudo
type: string
nullable[true]: true
unique[false]: true
```
```
