# Intégration de BIDS dans Shanoir

Spécification BIDS: https://bids-specification.readthedocs.io/en/latest/02-common-principles.html

## Import

Utilisation d'une API d'import, qui sera à terme étoffée de plusieurs solutions techniques.
Plusieurs types d'import seront disponibles.
[NI] = Non implémenté
[DICOM/NIFTI]
1) [NI] Import depuis des images NIFTI dans le dossier rawData => Ignorer sourceData (DICOM)
2) [NI] Import depuis les images NIFTI dans le dossier rawData => Conserver rawData (DICOM)
3) Import depuis des images DICOM dans le dossier sourceData => Ignorer rawData (NIFTI)
4) [NI] Import depuis des images DICOM dans le dossier sourceData => Conserver rawData (NIFTI)

[EEG / SCAN / Autre]
[NI] Pour d'autres types de données, un import simple sera prévu.

[NI] Les fichiers "annexes" du dossier BIDS sont sauvegardés dans les dossiers associés.

#### Par l'interface 

De manière générale l'import par l'UI suit le déroulement suivant:

0) Selection du type d'import voulu et de l'étude concernée
1) Upload de l'archive
2) Vérification de la validité de l'archive (voir https://github.com/bids-standard/bids-validator)
3) Gestion des sujets => On parcoure les sujets présents dans le particpants.tsv, puis dans le dossier à importer (rawData ou sourceData) pour déterminer lesquels sont existants, lesquels il faut créer dynamiquement.
4) Lecture des données
5) Affichage à l'utilisateur de la hiérarchie de son fichier BIDS, il peut alors choisir les sujets à importer, les examens associés, la study card.
6) Import des données sujet par sujet

De manière générale, dans chaque dossier de sujet, peut se trouver un fichier de configuration permettant de gérer l'examen et la studycard.
**shanoir-import.json**
{
studyId: XX,
examinationId: XX,
studyCardId: XX
}
examinationId peut être mis à 0 pour demander une création automatique.

Le fichier **participants.tsv** permet de détailler les sujets existants, ou bien à créer s'ils ne le sont pas
- participant_id (name - mandatory)
- subject_identifier
- sex (M/F)
- birthdate (yyyy/mm/dd)
- manual_hemispheric_dominance (LEFT/RIGHT/null)
- language_hemispheric_dominance (LEFT/RIGHT/null)
- imaged_object_category (PHANTOM/LIVING_HUMAN_BEING/HUMAN_CADAVER/ANATOMICAL_PIECE/LIVING_ANIMAL/ANIMAL_CADAVER - mandatory)

#### Par l'API

Un utilisateur peut charger des données directement via l'API d'import, il doit alors impérativement renseigner les fichiers participants.tsv et shanoir-import.json.

## Stockage

Stockage sur le disque dans datasets-data/bids-data.

**BidsService** (datasets) 
Une classe permettant de construire, détruire, mettre à jour et gérer un dossier BIDS sur le disque en prenant en entrée une étude, un sujet ou un examen.

Pour les données, d'IRM, il existe un challenge pour connaître le type de données entre:
- Données fonctionnelles
- Données anatomiques
- Données de diffusion

En effet, dans le format BIDS, les données sont réparties dans des dossiers associés à ces types (func/anat/dwi).
Pour cela, nous devons stocker cette information dans les données pour pouvoir construire efficacement le dossier BIDS et réussir à déterminer à l'import le type de données.
Il n'y a pas de règle précise pour réussir à catégoriser ces données, c'est en général spécifiques aux données d'acquisition et au constructeur de la machine d'acquisition. Ces informations se retrouvent en général dans les règles associées aux study-card.

## Visualisation

1) Utilisation d'un object composite pour imiter la structure de dossier/ fichier.

**BidsElement** => **BidsFile**

2) Utilisation d'une classe **BidsDeserializer** pour créer une arborescence de BidsElement depuis un dossier BIDS sur le disque.

3) Affichage de cette arborescence dans le front.  

## Export

### Depuis l'interface

L'export au format BIDS se fait depuis une étude.
Pour le moment, il est uniquement possible de télécharger l'ensemble du répértoire (attention, taille limite de l'archive = 5Gb).
=> Implémenter un choix de sujets à exporter lors de l'export
=> Implémenter la possibilité d'exporter sujet par sujet depuis la visualisation de l'étude

### Depuis l'API

Il est aussi possible d'exporter au format BIDS depuis l'API
- Une étude complète
- [NI] Un sujet
- [NI] Un dataset 