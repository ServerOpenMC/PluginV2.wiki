## ⚙ Les Conventions
***
Les conventions, d'après [cette page](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html) sur le site d'Oracle, sont les suivantes :
Les noms doivent être en anglais, peu importe la chose nommée.

| La Chose Nommé                                       | Règle | Exemple   |
|------------------------------------------------------|-------|-----------|
| **Package**                                          | Toujours en miniscules et tous les mots sont collés sans caractère entre (pas d'_). Le nom doit être simple et sans caractères spéciaux (uniquement les caractères ASCII, donc pas d'accents). Le nom du package doit au possible rester un seul mot.	    | fr.openmc.features    |
| **Classes, Interfaces, Enums, Records, Annotations** | 30    | class SpawnManager;     |
| **Méthodes**                                         | 22    | getInstance()<br>clone()
|
| **Variables**                                        | 30    | int numberOfPlayers<br>String playerName
|
| **Constantes et membres d'enums**                    | 22    | static final int MIN_WIDTH = 4; |