<details>
<summary>

## Détection des incohérences

</summary>

Par incohérence, s'entend tout chevauchement des plages horaires des créneaux associés à une même salle.\
Les incohérences sont détectées à l'aide d'une fonction **_intersection_** définie dans le module` plageHoraire.js`, qui renvoie `true` si les plages se chevauchent, `false` sinon.

</details>
<details>
<summary>

## Vérification des créneaux parsés

</summary>

La commande `verifier` est en charge de la détection d'éventuelles incohérences dans les créneaux issus du _parsing._

Cette vérification est effectuée par la fonction **_verify_** du module `commandsAction.js` qui teste, à l'aide de la fonction **_plageHoraire.intersection_** précédemment décrite, la présence de chevauchements entre plages horaires.

Un message d'erreur indiquant les créneaux en conflit s'affiche à chaque détection d'incohérences.
</details>