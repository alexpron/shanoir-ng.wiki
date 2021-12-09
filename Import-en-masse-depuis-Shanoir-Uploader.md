Il est possible d'importer plusieurs patients depuis un PACS en configurant un fichier CSV.
Pour cela, aller dans le menu "Import" / "From CSV"

Sélectionner un fichier CSV suivant ce format, séparé par des virgules :
- Patient IPP : L'identifiant unique du patient dans le PACS. Il peut remplacer le nom/prénom, c'est celui-ci qui est pris en compte en priorité. Peut être vide
- Patient name : Nom du patient tel qu'il apparait dans le PACS
- Patient surname : Prénom du patient tel qu'il apparait dans le PACS
- Study ID : L'ID de l'étude coté Shanoir
- Studycard Name : Le nom de la study card utilisé coté shanoir. Elle sera utilisée par défaut si la machine du DICOM n'est pas trouvée coté Shanoir
- Subject name : Le nom du patient tel qu'il doit apparaitre coté Shanoir. Attention, celui-ci doit être unique (il est donc pertinent de faire apparaitre le nom de l'étude)
- Study filter : Filtre à appliquer au niveau de l'étude dans le DICOM, Peut être une liste séparée par des ';' et contenir des * et/ou des !
- Acquisition filter :  Filtre à appliquer au niveau de l'acquisition dans le DICOM, Peut être une liste séparée par des ';' et contenir des * (wildcard) et/ou des ! (Négation)
- Minimum date : Année minimum à partir de laquelle les données seront sélectionnées. Peut-être mis à 0 pour tout sélectionner
- Exam comment : Commentaire qui sera affiché sur l'examen. Peut-être vide.



Exemple de ligne du CSV
Sans IPP :
,,NOM,PRENOM,202,SC_CT_OPTIMA_CT,Test04,!*inj*,Crane sans IV,2017,comment
Avec IPP :
123456789,,, ,202,SC_CT_OPTIMA_CT,Test04,!*inj*,Crane sans IV,2017,commentaire2IPP

Exemple de filtre:
- !Crane			 => on exclue la valeur "Crane"
- !*Crane*		 => on exclue toutes les valeurs contenant crane
- *Crane;!*Injection* 	 => On inclue toutes les valeurs terminant par crane et ne contenant pas le terme "Injection"

NB : Les majuscules ne sont pas importantes

NB2 : le ";" indique un opérateur ET, la série/étude doit respecter toutes les conditions en même temps pour être sélectionnée

NB3 : Pour réaliser un "ou", il suffit de dupliquer la ligne du patient avec des conditions spécifiques

Ensuite, on peut observer l'évolution de l'import et les différents échecs (s'il y en a) sur l'écran suivant.