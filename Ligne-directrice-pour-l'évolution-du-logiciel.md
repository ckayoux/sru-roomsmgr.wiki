A ce stade, le logiciel comprend toutes les spécifications prévues dans le cahier des charges de la société AubeDev. Cependant, plusieurs points d'amélioration restent à traiter.

Actuellement il y a 5 TODOs dans le code et 3 tickets ouverts. 
Parmi ceux-ci, 3 points d'amélioration seraient intéressants à traiter en priorité. :

1. Le premier problème à résoudre serait de résoudre le ticket #15 concernant la commande $sallesLibresPourPlageHoraire.

2. Le deuxième problème serait de standardiser le langage utilisé pour nommer les variables et les méthodes dans le code. En effet, plusieurs autres équipes pourraient être amenées à maintenir ce code à jour et afin de faciliter leur compréhension du code, ce dernier pourrait être entièrement en anglais. Cela permettrait à des équipes de nationalités étrangères de travailler ensemble dans des conditions favorables. 
Voici des exemples illustrateurs :
- nom de commande : `$coursWhichSalles` -> `$courseWhichClass`
- variable : `var parsedCreneaux` -> `var parsedSlots`

3. Enfin, il serait intéressant d'ajouter des tests unitaires. Il se peut que le logiciel se développe et qu'en devenant plus complexe, il devienne impossible de garantir son fonctionnement sans tests unitaires fiables.

 