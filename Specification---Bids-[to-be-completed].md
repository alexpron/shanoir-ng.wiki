# Intégration de BIDS dans Shanoir

Spécification BIDS: https://bids-specification.readthedocs.io/en/latest/02-common-principles.html

## Format de données

### Import

Utilisation d'une API d'import, qui sera à terme étoffée de plusieurs solutions techniques


### Stockage

Stockage sur le disque dans datasets-data/bids-data.

**BidsService** (datasets) 
Une classe permettant de construire, détruire, mettre à jour et gérer un dossier BIDS sur le disque en prenant une étude en entrée, ou un sujet.

### Visualisation

1) Utilisation d'un object composite pour imiter la structure de dossier/ fichier.

**BidsElement** => **BidsFile**

2) Utilisation d'une classe **BidsDeserializer** pour créer une arborescence de BidsElement depuis un dossier BIDS sur le disque.

3) Affichage de cette arborescence dans le front.  
