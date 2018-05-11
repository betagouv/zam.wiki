[[_TOC_]]

# Sources des textes de loi

## Assemblée nationale

Exemples :

<http://www2.assemblee-nationale.fr/documents/notice/15/projets/pl0778/(index)/projets-loi>

<http://www.assemblee-nationale.fr/15/textes/0778.asp>


# sources des amendements

## Assemblée Nationale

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

### data

- format : XML ou json 
- des gros fichiers zippés contenant toutes les données de la 15ème législature
- mis à jour quotidiennent (seulement)

```
wget curl http://data.assemblee-nationale.fr/static/openData/repository/15/loi/amendements_legis/Amendements_XV.json.zip
unzip Amendements_XV.json.zip
 jq '.textesEtAmendements.texteleg[] | select(.refTexteLegislatif[12:16] == "0778") .amendements .amendement [] | select(.identifiant .numero == "168")' Amendements_XV.json 
```

### API pour gouvernement

- API privée
- format XML dénormalisé (et obsolète)
