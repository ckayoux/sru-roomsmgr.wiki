<details>
<summary>

## Principe

</summary>

<span dir="">Toutes les fonctionnalités proposées par ce logiciel exploitent un jeu de données construit à partir de fichiers d’emplois du temps.\
Encodés au format</span>` .cru`<span dir="">, ceux-ci listent les créneaux horaires d’occupation des salles pour chaque unité d’enseignement.</span>\
<span dir="">La totalité des créneaux décrits dans le fichier</span>` ./data/undefined/edt.cru` <span dir="">seront lus, **indifféremment des noms de cours associés.**\
Les répertoires de la forme </span>`./data/XY/`<span dir=""> - où _XY…_ sont des lettres en majuscules (il peut y en avoir une ou plusieurs) - peuvent chacun contenir un fichier </span>`edt.cru`<span dir="">. Seuls les créneaux associés à des **cours dont le nom commence par l’une des lettres du nom du répertoire** seront lus. Par exemple, dans l’emploi du temps _./data/B/edt.cru_, les créneaux du cours _BI01 et BS42_ seront lus, mais pas ceux du cours _GL02_.</span>

</details>
<details>
<summary>

## Balayage des fichiers

</summary>

Nous supposerons ici que le répertoire `./` est le répertoire où se trouve le script `client.js`.

Le module `filesReader.js` définit une classe `filesReader` à laquelle sont associés une **liste de fichiers** _files_ et une **liste de créneaux parsés** _parsedCreneaux_.

A son instanciation, la classe `filesReader` appelle sa méthode `getDirectories` pour balayer le contenu du répertoire `./data/` et récupérer tous les fichiers `edt.cru`:\
\+ Qui se trouvent dans le répertoire `./data/undefined/`\
\+ Qui se trouvent dans les répertoires nommés avec des lettres en majuscules

La méthode `readAllFiles` pourra ensuite être appelée : elle appellera pour chacun des fichiers de la liste de fichiers _files,_ la méthode `readFile` qui effectue son parsing (à l'aide de `parser.js`) et ajoute à la liste de créneaux parsés _parsedCreneaux_ chacun des créneaux lus.

Les listes de créneaux parsées pour chacun des fichiers d'emploi du temps sont concaténées pour en former une seule. A la fin de l'exécution de readAllFiles, _parsedCreneaux_ contient tous les créneaux encodés par les fichiers `edt.cru` chargés et peut être utilisée pour réaliser les différents traitements de valeur pour l'utilisateur.

</details>
<details>
<summary>

## Parsing

</summary>

Le module `parser.js` définit une classe `parser` à laquelle sont associés une **liste de créneaux parsés** _parsedCreneaux_ et différents paramètres conditionnant l'affichage des erreurs et des messages d'information.\
\
Méthodes inhérentes à la lecture séquentielle du texte :\
\+ **_tokenize_** : Transforme le texte en un _array_ de _tokens_ syntaxiques, sur la base des séparateurs `/ // , \r\n \n \r =`.\
\+ **_next_** : élimine le premier élément de l'array de _tokens_ pour placer le suivant en tête de liste\
\+ **_expect_** : teste la correspondance de l'élément en tête de liste avec le symbole passé en paramètre, affiche un message d'erreur en cas de non-correspondance.

Un autre jeu de méthodes est dédié à l'analyse syntaxique des différents objets manipulés par le logiciel (**_cours, creneau_** ...). L'objet de plus haut niveau est le cours, puisqu'un cours est défini par un ensemble de créneaux, qui eux-mêmes sont associés à des plages horaires et à des salles.

La méthode **_parse_** effectue, à partir d'un array de _tokens_ syntaxique, le balayage de l'ensemble des cours encodés dans le texte et en extrait les créneaux qu'elle ajoute à sa liste de créneaux _parsedCreneaux_.\
En fin d'exécution, la liste de créneaux parsés contient tous les créneaux valides encodés dans la chaîne lue.

</details>