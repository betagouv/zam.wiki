## La lecture créée n'a pas le bon texte

On vérifie l'état de la lecture concernée :

    select * from lectures order by created_at desc limit 1;

Surtout pour avoir son pk :

lecture pk 39 => Première lecture – Séance publique

On regarde le numéro de texte associé :

    select * from textes where pk = 2383;

Et c'est là où on réalise que ça n'est pas le bon !

texte pk 2383 => 404

On regarde si le bon n'existe pas déjà :

    select * from textes where numero = 525;

s'il n'y a pas celui que je veux, je le crée :

    INSERT INTO textes (uid, type_, chambre, session, numero, titre_long, titre_court, date_depot, created_at, modified_at) VALUES ('FAKE-UID-TSN2', 'PROJET', 'SENAT', 2018, 525, 'projet de loi relatif à l''organisation et à la transformation du système de santé', 'Système de santé', '2019-05-24', now(), now());

Attention à changer le FAKE-UID à chaque fois…

Maintenant on va chercher son pk :

    select * from textes where numero = 525 order by created_at desc limit 1;

pk => 5006

On met ensuite à jour la lecture concernée :

    update lectures set texte_pk=5006 where pk = 39;

Pour terminer on supprime les contenus qui ne sont plus pertinents :

```sql
begin;
delete from amendement_user_contents where amendement_pk in (select pk from amendements where lecture_pk = 39);
delete from events where amendement_pk in (select pk from amendements where lecture_pk = 39);
delete from amendements where lecture_pk = 39;
commit;
```

Ensuite on va sur l'interface, on rafraichit manuellement et on 🙏 