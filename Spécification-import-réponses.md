Pour rappel, le chargement d'un tableau de réponses est l'alternative à la saisie manuelle des réponses dans l'outil et permet d'associer en un seul coup plusieurs objets, avis, réponses à plusieurs amendements et/ou à les placer directement sur une table / dans une boîte.

Vous pouvez y accéder via l'item « Options avancées » dans le menu depuis l'index (ou toute autre page de la lecture) : 

![Champ de téléversement des réponses](https://github.com/betagouv/zam/blob/3d43c675d42d72a8c98f510632fea0b4e478a55c/wiki_images/champ-reponses.png)

Le fichier CSV doit répondre à 2 contraintes afin d'être « compris » par l'outil. 

A noter : si vous avez déjà reçu des amendements, exporter un tableau excel de Zam peut utilement servir de base pour la création d'un tableau d'import car toutes les colonnes dont il est question ci-dessous sont déjà présentes dans l'export.

## Les colonnes obligatoires du tableau

Le tableau doit comprendre (au moins) 4 colonnes. Elles peuvent être vides, mais doivent être présentes, c'est-à-dire qu'à la première ligne du tableau, on trouve au moins 4 titres de colonnes, qui correspondent à ceux ci-dessous :

- la colonne "Num amdt" contenant le numéro des amendements ; elle doit être libellée exactement comme ceci : `Num amdt` ; elle comporte uniquement des numéros sous forme de chiffres (pas de lettre donc notamment pas de mention relative à la rectification éventuelle de l'amendement, pas d'espace)
- la colonne "Objet amdt" contenant traditionnellement la reformulation en une phrase courte du contenu de l'amendement ; elle doit être libellée exactement comme ceci : `Objet amdt` ; elle comporte du texte (chiffres, lettres et ponctuation... pas d'interdit particulier)
- la colonne "Avis du Gouvernement" contenant la position sur l'amendement ; elle doit être libellée exactement comme ceci : `Avis du Gouvernement` ; elle comporte forcément l'un des 9 avis possibles, écrits exactement comme ceci (respecter les majuscules, les accents, les espaces) : `Favorable` ; `Défavorable` ; `Favorable sous réserve de` ; `Retrait` ; `Retrait au profit de` ; `Retrait sinon rejet` ; `Retrait sous réserve de` ; `Sagesse` ; `Satisfait donc rejet`
- la colonne "Réponse" contenant les éléments de réponse appuyant l'avis ; elle doit être libellée exactement comme ceci : `Réponse` ; elle comporte du texte (chiffres, lettres et ponctuation... pas d'interdit particulier)

NB : si le contenu de la colonne réponse est vide (mais que le titre de colonne est présent), l'outil récupèrera l'avis mais laissera vide le champ réponse.
NB : si d'autres colonnes que ces 4 là sont présentes dans le tableau, c'est sans impact, le chargement passera quand même.

On qualifie ces colonnes d'obligatoires car il est nécessaire qu'elles soient présentes dans le tableau pour que l'import passe, c'est-à-dire pour que l'outil comprenne le tableau. Comme indiqué ci-dessus, leur contenu peut être vide, mais la première ligne du tableau doit obligatoirement contenir ces 4 libellés.

## Les colonnes optionnelles du tableau

Vous avez la possibilité d'importer des commentaires relatifs à l'amendement. Pour ce faire, la colonne "Commentaires" doit être ajoutée au tableau ; elle doit être libellée exactement comme ceci : `Commentaires` ; elle comporte du texte (chiffres, lettres et ponctuation... pas d'interdit particulier).

Vous avez également la possibilité d'importer des affectations, donc de placer des amendements sur des tables ou des boîtes (et même de créer des boîtes) grâce au tableau.
Pour ce faire, les 3 colonnes "Affectation (email)", "Affectation (nom)" et "Affectation (boite)" doivent être ajoutées au tableau ; elles doivent être libellées exactement comme ceci : `Affectation (email)`, `Affectation (nom)` et `Affectation (boite)`.
La colonne "Affectation (email)" comporte une adresse courriel valide correspondant à l'adresse de la table sur laquelle poser l'amendement ; ex : "micheline.dupont@ministere.gouv.fr". Attention, l'utilisateur concerné doit avoir été invité à participer au dossier législatif pour pouvoir accéder à sa table.
La colonne "Affectation (nom)" comporte le nom de la personne ; ex : "Micheline Dupont".
Pour poser l'amendement sur la table de Micheline Dupont, il suffit de renseigner la colonne "Affectation (email)" (en revanche, le seul remplissage de la colonne "Affectation (nom)" ne suffit pas à poser l'amendement sur la table de Micheline).
La colonne "Affectation (boite)" comporte l'intitulé de la boîte sur laquelle poser l'amendement / la boîte à créer ; ex : "contributions externes".

On qualifie ces colonnes d'optionnelles car l'import pourra tout à fait passer sans qu'elles soient inclues dans le document et même si aucune cellule ne contient ce libellé dans la première ligne du tableau.

## Le format du tableau

Si vous partez d'un tableau Excel, il faut le convertir en CSV : pour cela, il suffit de faire un _Enregistrer sous_ et de sélectionner dans la liste le format CSV séparateur point-virgule. 

![Choix export Excel](https://github.com/betagouv/zam/blob/master/wiki_images/choix-export-excel.png)

En plus du format CSV, il faut s'assurer que le document est enregistré dans le bon encodage. Par défaut, votre document est généralement en encodage ANSI or nous voulons de l'UTF-8. Pour traduire le document dans le bon encodage, il faut passer par le bloc-notes. Ouvrez votre document CSV :

![Icône Bloc-notes](https://github.com/betagouv/zam/blob/master/wiki_images/icone-bloc-notes.png)

Faites un _Enregistrer sous_ en sélectionnant l'encodage UTF-8.

![Enregistrement Bloc-notes](https://github.com/betagouv/zam/blob/master/wiki_images/enregistrement-bloc-notes.png)


Votre document est prêt à être chargé sur l'outil ! :)

N'hésitez pas à nous contacter (contact@zam.beta.gouv.fr) en cas de question ou problème.