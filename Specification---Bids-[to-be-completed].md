# Intégration de BIDS dans Shanoir

Spécification BIDS: https://bids-specification.readthedocs.io/en/latest/02-common-principles.html

## Format de données

### Import

Utilisation d'une API d'import, qui sera à terme étoffée de plusieurs solutions techniques.
Plusieurs types d'import seront disponibles.

1) Import depuis des images DICOM dans le dossier sourceData (par défaut)
2) Import depuis des images DICOM dans le dossier sourceData, mais en conservant les niftis du dossier rawData
3) Import depuis des images nifti dans le dossier rawData

#### Par l'interface 

De manière générale l'import par l'UI suit le déroulement suivant:

0) Selection du type d'import voulu et de l'étude concernée
1) Import de l'archive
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

### Stockage

Stockage sur le disque dans datasets-data/bids-data.

**BidsService** (datasets) 
Une classe permettant de construire, détruire, mettre à jour et gérer un dossier BIDS sur le disque en prenant une étude en entrée, ou un sujet.

### Visualisation

1) Utilisation d'un object composite pour imiter la structure de dossier/ fichier.

**BidsElement** => **BidsFile**

2) Utilisation d'une classe **BidsDeserializer** pour créer une arborescence de BidsElement depuis un dossier BIDS sur le disque.

3) Affichage de cette arborescence dans le front.  
