## ⚙ Les Conventions
***
Les conventions, d'après [cette page](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html) sur le site d'Oracle, sont les suivantes :
Les noms doivent être en anglais, peu importe la chose nommée.

| La Chose Nommé                                       | Règle | Exemple   |
|------------------------------------------------------|-------|-----------|
| **Package**                                          | Toujours en miniscules et tous les mots sont collés sans caractère entre (pas d'_). Le nom doit être simple et sans caractères spéciaux (uniquement les caractères ASCII, donc pas d'accents). Le nom du package doit au possible rester un seul mot.	    | fr.openmc.features    |
| **Classes, Interfaces, Enums, Records, Annotations** | Toujours en PascalCase. Utilisez uniquement des noms. Évitez les acronymes ou abréviations.    | class SpawnManager;     |
| **Méthodes**                                         | Son nom commence par un verbe. En camelCase    | getInstance()<br>clone()|
| **Variables**                                        | Toujours en camelCase, évitez les abréviations et les noms raccourcis comme nbr. Pas d'_ ou de $ au début. L'utililité de la variable devrait être compréhensible en regardant le nom.    | int numberOfPlayers<br>String playerName|
| **Constantes et membres d'enums**                    | Les constantes dont la déclaration commence par static final sont nommées en UPPER_SNAKE_CASE, avec comme pour les variables, un nom qui décrit clairement leur utilité.	    | static final int MIN_WIDTH = 4; |