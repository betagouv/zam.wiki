Voir aussi : [[données utilisées par Zam]]

# Assemblée nationale

## Projets de loi

Liste des projets de loi (HTML) : <http://www2.assemblee-nationale.fr/documents/liste/%28type%29/projets-loi>

Un projet de loi (HTML) :

- avec la navigation : <http://www2.assemblee-nationale.fr/documents/notice/15/projets/pl0778/(index)/projets-loi>

- juste le texte : <http://www.assemblee-nationale.fr/15/textes/0778.asp>

## sources des amendements

### fonction recherche du site web

- page : <http://www2.assemblee-nationale.fr/recherche/amendements>
- format tabulaire encapsulé dans du json
- mis à jour au fil de l'eau

<http://www2.assemblee-nationale.fr/recherche/query_amendements?id=S-AMANR5L15PO59051B778N168&leg=15&typeRes=doc>

### eliasse

- page http://eliasse.assemblee-nationale.fr
- format : json
- mis à jour au fil de l'eau

exemple :

<http://eliasse.assemblee-nationale.fr/eliasse/amendement.do?legislature=15&bibard=778&bibardSuffixe=&organeAbrv=CION_LOIS&numAmdt=CL168>

### opendata

- format : XML ou json 
- des gros fichiers zippés contenant toutes les données de la 15ème législature
- mis à jour quotidiennent (seulement)
- [doc opendata de l'assemblée nationale](http://www.assemblee-nationale.fr/opendata/Index_pub.html)
- [des schéma xsd plus à jour](https://framagit.org/parlement-ouvert/schemas-assemblee)

```
wget curl http://data.assemblee-nationale.fr/static/openData/repository/15/loi/amendements_legis/Amendements_XV.json.zip
unzip Amendements_XV.json.zip
 jq '.textesEtAmendements.texteleg[] | select(.refTexteLegislatif[12:16] == "0778") .amendements .amendement [] | select(.identifiant .numero == "168")' Amendements_XV.json 
```

### API pour gouvernement

- API privée
- format XML dénormalisé (et obsolète)

# Sénat

## Amendements

Les amendements vivent dans [AMELI](http://data.senat.fr/ameli/), une base de données PostgreSQL 8.4 dont le schéma est documenté [ici](https://framagit.org/parlement-ouvert/tricoteuses-daemon/blob/master/doc/ameli-schema.png).

Il est possible de récupérer un dump complet de la base (voir [tricoteuses-daemon](https://framagit.org/parlement-ouvert/tricoteuses-daemon) pour un exemple), mais ce n'est pas forcément la manière la plus simple d'accéder aux données, ni la plus rapide (la périodicité de mise à jour des dumps n'est pas précisée).

Il est aussi possible de requêter des informations « en temps réel » depuis cette base via des requêtes HTTP : 

- liste de tous les amendements déposées pour un projet de loi, par ordre de dépôt, au format CSV : <http://www.senat.fr/amendements/2017-2018/63/jeu_complet_2017-2018_63.csv>
- liste de tous les amendements discutés en séance (sous-ensemble des précédents), par ordre de passage, au format JSON : <http://www.senat.fr/enseance/2017-2018/63/liste_discussion.json>

## Autres pistes

- exploiter la [liste des projets de loi sur le point d'être examinés au Sénat](http://www.senat.fr/dossiers-legislatifs/textes-recents.html)


# autres sources

## regards citoyens

<https://www.regardscitoyens.org/> :

### des libs pour extraire les données des parlements

- <https://github.com/regardscitoyens/anpy>
- <https://github.com/regardscitoyens/senapy>

### une API web pour accéder à l'open data des parlements

<https://git.regardscitoyens.org/regardscitoyens/parlapi>

### Le moissoneuses à amendements de nosdeputes.fr et nossenateurs.fr

<https://github.com/regardscitoyens/nosdeputes.fr/tree/master/batch/amendements>

## les projets legilibre et bureau ouvert

<https://framagit.org/parlement-ouvert/>

<https://github.com/Legilibre>

En particulier :

### assemblee-nationale.sh

Extraction des donnees du site web de l'A.N. par feuilles XSLT.

<https://framagit.org/parlement-ouvert/assemblee-nationale.sh>

### tricoteuse

Des moissonneuse en "temps réel", pour l'A.N. et le sénat.

<https://framagit.org/parlement-ouvert/tricoteuses-daemon>

### Archeo-lex

Transforme la code de la loi en markdown + git

<https://github.com/Legilibre/Archeo-Lex>

### legi

manipule les archives de la base LEGI

<https://github.com/Legilibre/legi.py>