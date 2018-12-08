# Postgres

On suppose que postgres a déjà été installé. Pour créer un groupe de base de données, on recommande les étapes:

- Création utilisateur administrateur (typiquement *postgres*) au niveau UNIX si possible (MacOSX ?)
- Création du répertoire censé contenir le groupe de base de données
- Passage en utilisateur *postgres* au niveau UNIX (si possible)
- *initdb* option importante pour initialisation base de données
  - --pgdata/-D : chemin vers le répertoire du cluster
  - --pwprompt/-W : mot de passe admin DB
  - --locale typiquement "en_US.UTF-8"
  - -E encodage "UTF8"
- Fichiers importants
   - Postgresql.conf: Port d'écoute
   - pg_hba.conf: Authentification à la base
- Extensions (en particulier intégration des langages R et Python ayavec Posgres) (pour plus tard)
- Création des utilisateurs avec leurs droits associés 

À la fin de ces étapes, un groupe de bases de données a été créee et est prêt à acceuillir des bases.

On peut créer une base de données avec la commande *createdb*.

Pour se connecter à un serveur Postgres, utilser *psql*.

# Création de la table

La commande très élémentaire de création de la table:
```{sql}
CREATE TABLE fare(
       id char(40),
       fare numeric(5, 2),
       date timestamp,
       ilong double precision,
       ilat double precision,
       olong double precision,
       olat double precision,
       pcount integer);
```

La définition table peut être sans aucun doute améliorée (déclaration de clé, choix de types plus interessant, utilisation d'extension 
Postgres pour la gestion de séries temporelles). Cette version simple nous permet déjà de faire des requêtes SQL pour pas cher, même si 
elle est risible du point de vue d'un admin DB.


Pour copier un fichier csv à partir de l'entrée standard, la commande utilisé avec psql peut être utilisé:

```{sql}
\copy fare FROM stdin WITH (FORMAT CSV);
```

# À documenter

- Installation MacOSX
