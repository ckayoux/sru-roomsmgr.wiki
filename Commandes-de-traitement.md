<details>
<summary>

## $coursQuellesSalles

</summary>

`$coursQuellesSalles <cours> [OPTIONS]`\
Cette commande permet de consulter les salles associées à un cours et leurs caractéristiques (SPEC 3)

## **<span dir="">Fonctionnement :</span>**
- A partir du fichier .cru , on parse les données à l'aide la fonction `readFileByFirstLetter` qui permet de donner tous les créneaux en fonction de la première lettre du cours. 

- Une fois le fichier parsé, on vérifie qu'il existe des créneaux. S'il existe des créneaux, alors nous faisons appel à la fonction `coursWhichSalle` qui se trouve dans le fichier **commandsAction.js**.

- Cette fonction nous retourne toutes les salles associées au cours demandé et leurs capacité maximale.

</details>


<details>
<summary>

## $capaciteMaxSalle

</summary>

`$capaciteMaxSalle <salle>`\
Cette commande permet de consulter la capacité maximale d’une salle donnée (SPEC 4)

## **<span dir="">Fonctionnement :</span>**
- Nous allons lire tous les fichiers .cru qui sont dans le répertoir /data/. On va parser les données à l'aide la fonction `readAllfiles` qui se trouve dans la classe **filesReader.js** qui permet de donner tous les créneaux de tous les fichiers.

- Une fois les fichiers parsés, on vérifie que la salle existe en utilisant la fonction `doIfSalleExiste` qui se trouve dans le fichier **commandsAction.js**. Si la salle existe, alors nous donnons la capacité maximale en appelant la fonction `capaciteMaxSalle` qui se trouve dans le fichier **commandsAction.js** et qui va récupérer tous les créneaux qui correspondent à la salle donnée et ainsi prendre le maximum de la capacité prévue par chaque créneau.

</details>



<details>
<summary>

## $plageHoraireLibrePourSalle

</summary>

`$plageHoraireLibrePourSalle <salle>`\
Cette commande permet de consulter les plages horaires pour lesquelles une salle donnée est libre (SPEC 5)

## **<span dir="">Fonctionnement :</span>**
- Nous allons lire tous les fichiers .cru qui sont dans le répertoir /data/. On va parser les données à l'aide la fonction `readAllfiles` qui se trouve dans la classe **filesReader.js** qui permet de donner tous les créneaux de tous les fichiers.

- Une fois les fichiers parsés, on vérifie que la salle existe en utilisant la fonction `doIfSalleExiste` qui se trouve dans le fichier **commandsAction.js**. Si la salle existe, alors nous appelons la fonction `plageHoraireLibrePourSalle` qui se trouve dans le fichier **commandsAction.js** et qui affiche toutes les plages horaires pour lesquelles la salle donnée est libre. 

- Pour donner toutes les plages horaires libres, la fonction `plageHoraireLibrePourSalle` suppose que les plages horaires de 8h00 à 20h00 sont libres et réduit l'intervalle en vérifiant que la plage est toujours libre, dans le cas contraire, on ajoute une nouvelle borne et on recommence jusqu'à temps que tous les intervalles entre 8h00 et 20h00 aient été vérifiés.

</details>

****