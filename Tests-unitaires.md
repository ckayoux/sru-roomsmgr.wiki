Plusieurs tests unitaires visant à vérifier le fonctionnement des fonctionnalités principales ont été mis en place.

## Consignes de maintenance

Dans l'objectif de garantir le fonctionnement du logiciel et de faciliter son évolution, les tests unitaires seront un outil particulièrement appréciable.

### Environnement de test

* Les tests actuellement disponibles sont réalisés à l'aide du module[ Jasmine](https://jasmine.github.io/).
* Veuillez veiller à ce que les tests unitaires restent strictement séparés du code source.
* Une division en plusieurs scripts de tests est opérée : on distinguera notamment les tests portant sur la sémantique des spécifications des tests portant sur leur aspect fonctionnel.
* Vous pouvez contribuer au test des fonctionnalités du logiciel en les exécutant sur votre propre système et en déclarant des tickets  accompagnés des logs décrivant les erreurs obtenues, en prenant soin de bien renseigner votre système d'exploitation ainsi que la version de votre interpréteur Node.

### Ajout de nouveaux tests unitaires

* Toute addition de nouveaux tests unitaires concernant des fonctionnalités déjà implémentées est la bienvenue, et constitue une amélioration de haute priorité pour ce projet logiciel.
* Toute nouvelle fonctionnalité sera préférablement accompagnée de ses tests unitaires.

### Modification de fonctionnalités existantes

* A présent que le logiciel est déployé, il est impératif que la mise en ligne de toute modification des modules déjà existants soit précédée de l'exécution des tests unitaires disponibles pour s'assurer qu'aucune fonctionnalité n'a été négativement impactée.
* Les tests unitaires concernés peuvent être réécrits dans le cadre d'un refactoring modifiant l'organisation du code source.

### 