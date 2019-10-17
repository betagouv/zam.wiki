## Sénat

### Amendements

Tous les amendements déposés :

`https://www.senat.fr/amendements/<SESSION>/<TEXTE>/jeu_complet_<SESSION>_<TEXTE>.csv`

`https://www.senat.fr/amendements/commissions/<SESSION>/<TEXTE>/jeu_complet_<SESSION>_<TEXTE>.csv`

### Dérouleur

Ordre de discussion des amendements en séance.

Cas général :
- `https://www.senat.fr/enseance/<SESSION>/<TEXTE>/liste_discussion.json`
- `https://www.senat.fr/encommission/<SESSION>/<TEXTE>/liste_discussion.json`

Dans le cas du PLF, il y a un `idtxt` par unité d'examen (1re partie, missions budgétaires ou assimilés, articles non rattachés) : 
`https://www.senat.fr/enseance/<SESSION>/<TEXTE>/liste_discussion_<ID_TXT>.json`


### Liste des sénateurs (open data)

Utilisé pour récupérer le nom et le groupe de l'auteur de l'amendement à partir de son identifiant (matricule).

`https://data.senat.fr/data/senateurs/ODSEN_GENERAL.csv`

### Dossiers législatifs récents (scraping)

Utilisé pour :
- alimenter la liste des dossiers législatifs
- créer automatiquement les lectures (numéro de texte et organe)

`https://www.senat.fr/dossiers-legislatifs/textes-recents.html` + `https://www.senat.fr/dossier-legislatif/rss/dosleg<TYPE><SESSION>-<TEXTE>.xml`


### Articles (scraping)

Utilisé pour récupérer le contenu des articles du texte, via les bibliothèques `tlfp` et `senapy` de Regards Citoyens.

`https://www.senat.fr/leg/<TYPE><SESSION>-<TEXTE>.html`


## Assemblée Nationale

### Amendements + dérouleur (« API » XML)

`http://www.assemblee-nationale.fr/eloi/<LEG>/amendements/<TEXTE>/<ORGANE>/liste.xml`

`http://www.assemblee-nationale.fr/<LEG>/xml/amendements/<TEXTE>/<ORGANE>/<NUM>.xml` (qui redirige vers `http://www.assemblee-nationale.fr/dyn/<LEG>/amendements/<TEXTE>/<ORGANE>/<NUM>.xml`)

### Dossiers législatifs (open data, mise à jour toutes les 24h)

Utilisé pour :
- alimenter la liste des dossiers législatifs
- créer automatiquement les lectures (numéro de texte et organe)

`http://data.assemblee-nationale.fr/static/openData/repository/14/loi/dossiers_legislatifs/Dossiers_Legislatifs_XIV.json.zip`

`http://data.assemblee-nationale.fr/static/openData/repository/15/loi/dossiers_legislatifs/Dossiers_Legislatifs_XV.json.zip`

### Organes et acteurs (open data, mise à jour toutes les 24h)

Utilisé pour :
- récupérer le nom et le groupe de l'auteur de l'amendement à partir de leurs identifiants (tribunId).
- récupérer le nom et le préfixe des commissions

`http://data.assemblee-nationale.fr/static/openData/repository/15/amo/tous_acteurs_mandats_organes_xi_legislature/AMO30_tous_acteurs_tous_mandats_tous_organes_historique.json.zip`

### Articles (scraping)

Utilisé pour récupérer le contenu des articles du texte, via les bibliothèques `tlfp` et `anpy` de Regards Citoyen.

`http://www.assemblee-nationale.fr/<LEG>/projets/pl<TEXTE>.asp`

`http://www.assemblee-nationale.fr/<LEG>/propositions/pion<TEXTE>.asp`

`http://www.assemblee-nationale.fr/<LEG>/ta-commission/r<TEXTE>-a0.asp`


