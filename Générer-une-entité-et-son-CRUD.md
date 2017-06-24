# Générer une entité
## Se placer dans le répertoire du projet
```bash
cd ~/development/aaaccueil/
```
## Commencer la génération
La génération se fait de façon interactive. Par conséquent, la génération est assez aisée puisque doctrine vous guide tout le long.
```bash
php bin/console generate:doctrine:entity
```
## Choisir le Bundle et le nom de l'entité
Après avoir lancé la commande, doctrine va vous demander dans quel Bundle vous voulez générer l'entité, ainsi que le nom de l'entité (sous la forme **Bundle:Entité**).

Sauf exception, ça sera toujours dans **AppBundle**.
```bash
The Entity shorcut name: AppBundle:NomEntite
```
## Choisir le format du mapping ORM
Pour faire la relation entre l'entité PHP et la table en BDD, doctrine a besoin de faire une correspondance. C'est le mapping. Pour se faire, je recommande **les annotations**.

De cette façon, les informations de mapping se trouvent dans le même fichier de classe de l'entité, ce qui est plus pratique à gérer que sur un fichier différent.

Appuyez sur **<Entrée>** pour valider la valeur par défaut.
```bash
Configuration format (yml, xml, php, or annotation) [annotation]:
```
## Décrire l'entité
Doctrine va avoir besoin de la liste des champs et leurs caractéristiques qui vont constituer votre entité.
Certaines caractéristique auront des valeurs par défaut, définies entre [ ].

Par défaut, le champs id sera généré en tant que clef primaire, pas besoin de l'ajouter.

*Exemple, avec le champ "pseudo" qui est une chaîne de caractères obligatoire et non unique :*
```bash
New field name (press <return> to stop adding fields): pseudo
Field type [string]:
Field lenght [255]: 200
Is nullable [false]: true
Unique [false]: false
```
Bien évidemment il faudra répéter jusqu'à ce que vous ayez défini tous vos champs.

Comme doctrine vous l'indique, appuyez sur **<Entrée>** une fois que votre entité est entièrement décrite.
## Confirmer la génération
Doctrine vous affiche ensuite un message de confirmation.

Il suffit d'appuyer sur **<Entrée>** pour valider la génération (yes étant la valeur par défaut).
```bash
Do you confirm generation [yes]?
```
# Générer le CRUD
## Se placer dans le répertoire du projet
```bash
cd ~/development/aaaccueil/
```
## Commencer la génération
Comme pour l'entité, la génération du CRUD se fait de façon interactive.
```bash
php bin/console generate:doctrine:crud
```
## Choisir l'entité dont vous voulez générer le CRUD
```bash
The Entity shorcut name: AppBundle:NomEntite
```
## Générer les actions d'écriture ?
Ici, vous avez le choix de ne générer que les actions de visualisation de l'entité (Détail + Liste) ou bien de générer également les actions d'écriture (Nouveau + Éditer + Supprimer).

Dans le premier cas il faut répondre **"no"** et dans le second, **"yes"**.

Généralement, on répondra **"yes"**.
```bash
Do you want to generate the "write" actions [no]: yes
```
## Choisir le format du mapping ORM
```bash
Configuration format (yml, xml, php, or annotation) [annotation]:
```
## Pré-fixage des routes
De base doctrine vous propose de pré-fixer vos routes par le nom de l'entité sélectionnée au début de la génération.

Par soucis de convention, il faudra utiliser le préfixe proposé (en appuyant sur **<Entrée>**).
```bash
Routes prefix [/nomEntite]:
```
## Confirmer la génération
```bash
Do you confirm generation [yes]?
```