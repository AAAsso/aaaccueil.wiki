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

