<details>
<summary>

# Architecture

</summary>

 L'architecture du logiciel est scindée en plusieurs modules :

* Le script principal, `client.js`. C'est le seul avec lequel l'utilisateur final est amené à interagir.\
  Il définit une interface en lignes de commandes à l'aide du framework [**Caporal**](https://www.google.com/search?client=firefox-b-d&q=caporal+js).\
  Chaque section délimite une commande, ses options et son aide embarquée. Les traitements sont délégués à d'autres scripts, celui-ci s'occupant principalement de l'affichage.\
  Le bloc d'actions d'une commande est typiquement structurée comme suit :\
  \+ Chargement et parsing des fichiers d'emploi du temps grâce au script `filesReader.js`.

  \+ Instanciation d'un objet de la classe `commandsActions` définie dans `commandsAction.js`, avec en paramètre les créneaux issus du _parsing_.\
  \+ Appel de la méthode de cet objet réalisant les traitements correspondants à la commande choisie.
* Le script `commandsAction.js` est appelé depuis `client.js` . Il centralise les traitements. A chacune des commandes définies dans le script client, correspond une fonction définie dans ce script. N'est pas responsable du chargement des fichiers d'emplois du temps.
* Le script `filesReader.js`, responsable du balayage et de la lecture des fichiers d'emploi du temps à charger. Fait appel au module `parser.js`.
* Le script `parser.js` , responsable du _parsing_ des emplois du temps. Défini sous la forme d'un premier jeu de fonctions maîtrisant le flux de données lues par le parseur, et d'un autre jeu de fonctions dont chacune est responsable de la lecture d'un token (un commentaire, une salle, un cours...) du fichier lu.
* Un script `occupation.js`, responsable de la production d'une visualisation du taux d'occupation des salles.

D'autres modules, spécialisés dans la définition des différentes structures de données utilisées et des opérations qui les concernent, sont définis dans le répertoire `objects`.

* `creneau.js` définit un créneau de cours et ses méthodes d'affichage.
* `plageHoraire.js` définit une plage horaire avec son heure de début et son heure de fin, étendue sur un et un seul jour.
* `horaire.js` décrit un horaire avec un nombre d'heures et de minutes valide, et les méthodes de comparaison associées.
* `weekDays.js` définit la correspondance entre le texte correspondant aux jours de la semaine et leur encodage dans les fichiers d'emploi du temps à l'aide d'un tableau associatif.

</details>
<details>
<summary>

# Conventions de développement

</summary>
Le développement des premières versions du logiciel a été fait dans le strict respect d'un ensemble de conventions qui devront être conservées lors de la maintenance du logiciel.

## Syntaxe

* Les lignes de code ne doivent **pas être terminées par des point-virgules.**
* L'indentation doit être constituée de caractères de **tabulation et non d'espaces**.
* Un saut de ligne doit être marqué entre chaque définition de fonction, par souci de lisibilité du code.

## Paradigme

* Une approche objet a été favorisée pour le développement des premières versions du logiciel et est à conserver pour les phases de développement prochaines. On évitera de définir des **classes**, auxquelles on préférera des fonctions de création d'objets et des définitions de méthodes sur prototypes d'objets.
* La plupart des relations d'association ont été définies à l'aide de tableaux associatifs (classe Map).
* Pour les opérations sur arrays, on préférera systématiquement une approche fonctionnelle (fonctions _filter, reduce, map ..._) à une approche procédurale.
* Pour les fonctions interagissant avec le système de fichiers local, on utilisera systématiquement des fonctions synchronisées (fs._readDirSync...)_.

## Architecture

* Les ajouts doivent être faits dans le module adéquat, correspondant aux composants concernés.
* On évitera de rédiger des commandes trop longues dans le script client. On leur préfèrera des appels à des fonctions d'autres modules.
* La modularité doit rester un objectif de haute importance.

## Interface utilisateur

* L'intégralité de l'interface utilisateur est en français. Tout ajout de fonctionnalités produisant un affichage visible par l'utilisateur ou requiérant sa saisie devront rester en français. L'utilisation de l'anglais pour les formats de saisie peut faire l'objet d'options.
* Les commandes devront être nommées en français, mais pourront avoir des alias traduits en anglais.

## Conventions de nommage

* Les noms de modules, de variables et de fonctions sont principalement écrits en français, mais des mots anglais sont utilisés pour décrire des objets ou des comportements inhérents aux champs lexicaux de l'algorithmique, de la programmation et de l'informatique (_find_, _match_, _read_, _get_, _set_...)
* Les commandes, comme les noms de fonctions, seront écrites en [camelCase](https://fr.wikipedia.org/wiki/Camel_case).

</details>