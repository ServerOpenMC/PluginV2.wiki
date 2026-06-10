iambibi_
iambibi_
IntelliJ IDEA
+1

gab400 — 07/06/2026 11:32
En fait c'est quoi le problème ? Précisément
iambibi_ [AWN],  — 07/06/2026 11:33
ça me generais des vecteurs trop puissant, comme je veux que ma grenouille fasse des sauts de 7-9 bloc (de base je voulais mettre 15).
et donc ma grenouyille litterament se tp tellement que le vecteur est trop tendu
je pense que la méthode de mc est adapté que pour des petits saut
malgré le nom LongJumpUtils mdr
gab400 — 07/06/2026 11:34
Hmmm
iambibi_ [AWN],  — 07/06/2026 11:37
je vais faire joue joue avec vecteur
iambibi_ [AWN],  — 07/06/2026 18:38
re
gab400 — Yesterday at 17:24
Forwarded
oh and this happened. i hated that. (spoil-tagged for arachnophobia)
Image

Satisfactory  •  Yesterday at 15:42
gab400 — Yesterday at 17:41
Image
gab400 — 14:47
Avant de contribuer, assurez-vous que les modifications que vous souhaitez apporter ne sont pas déjà en cours de développement !
Et si **vous avez une idée et qu'elle n'a pas été proposé**, faites une issue afin de prévenir le Staff et pensez à regarder si vous avez reçu un commentaire sur votre issue ! 
https://github.com/ServerOpenMC/PluginV2/issues

:warning: **AFIN DE DÉVELOPPER DES FEATURES OU DES FIXES, FAITE UNE BRANCHE DE VOTRE FORK (fix/<sujet>; feat/<sujet>; ...), SINON VOTRE FORK VOUS METTRA DES COMMITS ANCIENS DATANT DES AUTRES PR QUE VOUS AUREZ FAIT**

📮-Comment-contribuer-pour-le-plugin?.md
4 KB
Une issue peut être utilisé pour report un bug ou bien faire une proposition de features sans abus
_vérifier bien si une issue est identique à la vôtre._

**1️⃣ Etape 1 : La créer**

Vous cliquerez donc sur New Issue afin de la créer

❓-Comment-faire-une-issue-?.md
1 KB

**1️⃣ Étape 1 : Fork le repo PluginV2**
Cliquez sur "Fork" et suivez les instructions nécessaires pour créer votre fork
![image](https://github.com/user-attachments/assets/e955d84e-838e-4d1b-930d-2d2eaea08389)


**2️⃣ Étape 2 : Installer votre serveur**
Vous devez vous munir de la version de plus récente de paper [voir ici](https://papermc.io/downloads/paper)
Il devrait n'y avoir aucun plugin nécessaire or, je vous conseille de vous munir des plugins à la version la plus récente ! (si possible) : 
- ItemAdder
- ProtocolLib
- PlacerHolderAPI
- LuckPerms
- WorldEdit
- WorldGuard

⚠️ Cette feature est à moitié prise en charge ! Il peut y avoir des erreurs dans le lancement ! Si c'est le cas, faites nous le savoir

**3️⃣ Etape 3 : Lancer le .jar du serveur**
Vous devrez donc lancer votre serveur via le paper.jar que vous avez téléchargé précédemment. N'oubliez pas d'accepter l'eula de Mojang.
Ensuite il vous manquera plus qu'à faire une installation basique en pensant à mettre les plugins dans le dossier "plugins" préalablement généré.

**4️⃣ Étape 4 : Connecter une base de données**
Vous devez connecter une base de données MySQL au plugin. Pour cela, créez une DB que vous pouvez nommer "openmc", changez la config (plugins/OpenMC/config.yml) pour y insérer l'url de votre DB.

### ❔ Des questions ou des difficultés ?
On vous invite donc à aller sur le [serveur discord](https://discord.gg/aywen-communaute-1161296442577653802) dans le salon taverne-devs-3d

📥-Comment-installer-OpenMC-?.md
2 KB
# Les APIs OpenMC

## Table des matières

* [MenuLib](#menulib)
  * [Créer un Menu](#créer-un-menu)
  * [Créer un ItemMenuBuilder](#créer-un-itemmenubuilder)
  * [Ouvrir le menu](#ouvrir-le-menu)

## MenuLib
### Créer un Menu
[MenuLib](https://githuc.com/XernasDev/menulib) est une librairie de menus Minecraft originellement créée à part d'OpenMC mais a été intégrée au projet pour l'adapter aux besoins. Elle permet de créer un menu très simplment, en créant une classe qui hérite de `Menu` :
```java
public class WikiMenu extends Menu {

    public WikiMenu(Player owner) {
        super(owner); // Constructeur obligatoire
    }

    @Override
    public @NotNull Component getName() {
        return Component.text("Menu name");
    }

    @Override
    public String getTexture() {
		return ""; // Texture ItemsAdder
    }

    @Override
    public @NotNull InventorySize getInventorySize() {
        return InventorySize.LARGEST; // Inventory Sizes: 9 (SMALLEST), 18, 27, 36, 45, 54 (LARGEST)
    }

    @Override
    public void onInventoryClick(InventoryClickEvent inventoryClickEvent) {
        // Déclenché lorsqu'un click est détecté dans le menu
    }

    @Override
    public void onClose(InventoryCloseEvent event) {
        // Déclenché lorsque le menu se ferme
    }

    @Override
    public @NotNull Map<Integer, ItemMenuBuilder> getContent() {
        Map<Integer, ItemMenuBuilder> content = new HashMap<>();

        // Ajoute les items ici :
        map.put(*slot, new ItemMenuBuilder(this, *Material, *itemMeta));

        return content;
    }

    @Override
    public List<Integer> getTakableSlot() {
        return List.of(); // Liste des slots ou l'on peut placer/retirer des items
    }
}
```
La méthode la plus importante ici est `getContent()` car c'est ici ou vous allez définir les items qui se trouveront dans le menu. Elle demande une Map avec un `int` et un `ItemMenuBuilder`. L'entier `*slot` est le numéro du slot dans l'inventaire (en partant de 0).

### Créer un ItemMenuBuilder
La classe `ItemMenuBuilder` regroupe beaucoup de fonctions qui permettent de bien gérer le fonctionnement du menu. Lorsqu'on créé un nouvel objet, il lui faut 2 à 3 paramètres :
- le menu dans lequel il se trouve (obligatroire) -> `this`
- l'item dont il prendra la forme (obligatoire) -> `Material` ou `ItemStack`
- un consumer d'`itemMeta` qui permet de définir plusieurs propriétés à l'item (facultatif)

Exemple :
```java
new ItemMenuBuilder(this, Material.BARREL, itemMeta -> {
    itemMeta.displayName(Component.text("Voir l'inventaire du joueur"));
    itemMeta.lore(List.of(
        Component.text("Vous permet de voir l'inventaire du joueur"),
        Component.text("Celui-ci ne saura pas que vous regardez son inventaire")
    ));
});
```

Vous pouvez aussi définir des actions à votre `ItemMenuBuilder` avec la méthode `setOnClick()` :
```java
new ItemMenuBuilder(this, Material.BARREL, itemMeta -> {
    itemMeta.displayName(Component.text("Voir l'inventaire du joueur"));
    itemMeta.lore(List.of(
        Component.text("Vous permet de voir l'inventaire du joueur"),
        Component.text("Celui-ci ne saura pas que vous regardez son inventaire")
    ));
}).setOnClick(iventoryClickEvent -> openInventoryFor(player));
```

### Ouvrir le menu
Une fois que cela est créé, vous pouvez, ouvrir le menu depuis n'importe où dans le code :
```java
new WikiMenu(player).open();
```

📚-Les-APIs.md
4 KB
Les conventions, d'après [cette page](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html) sur le site d'Oracle, sont les suivantes :
Les noms doivent être en anglais, peu importe la chose nommée.

| La Chose Nommé                                       | Règle                                                                                                                                                                                                                                                  | Exemple                                  |
|------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| **Package**                                          | Toujours en miniscules et tous les mots sont collés sans caractère entre (pas d'_). Le nom doit être simple et sans caractères spéciaux (uniquement les caractères ASCII, donc pas d'accents). Le nom du package doit au possible rester un seul mot.	 | fr.openmc.features                       |
| **Classes, Interfaces, Enums, Records, Annotations** | Toujours en PascalCase. Utilisez uniquement des noms. Évitez les acronymes ou abréviations.                                                                                                                                                            | class SpawnManager;                      |
| **Méthodes**                                         | Son nom commence par un verbe. En camelCase                                                                                                                                                                                                            | getInstance()<br>clone()                 |
| **Variables**                                        | Toujours en camelCase, évitez les abréviations et les noms raccourcis comme nbr. Pas d'_ ou de $ au début. L'utililité de la variable devrait être compréhensible en regardant le nom.                                                                 | int numberOfPlayers<br>String playerName |
| **Constantes et membres d'enums**                    | Les constantes dont la déclaration commence par static final sont nommées en UPPER_SNAKE_CASE, avec comme pour les variables, un nom qui décrit clairement leur utilité.	                                                                              | static final int MIN_WIDTH = 4;          |

✍️️-Les-Conventions.md
3 KB
# Les quêtes

## Table des matières

* [Vue d'ensemble](#vue-densemble)
* [Architecture du système](#architecture-du-système)
* [Guide d'implémentation](#guide-dimplémentation)
  * [Créer une nouvelle quête](#créer-une-nouvelle-quête)
  * [Enregistrer une quête](#enregistrer-une-quête)
  * [Gérer des événements spécifiques](#gérer-des-événements-spécifiques)
* [Composants du système](#composants-du-système)
  * [Récompenses](#récompenses)
  * [Progression](#progression)
* [Utilisation avancée](#utilisation-avancée)
  * [QuestBuilder](#questbuilder)
* [Bonnes pratiques](#bonnes-pratiques)

## Vue d'ensemble

Le système de quêtes permet d'implémenter des objectifs pour les joueurs dans le jeu. Il est conçu pour être flexible, permettant de créer diverses quêtes avec différents niveaux de complexité et de récompenses.

## Architecture du système

Le système est composé des éléments suivants :

| Composant           | Description                                                                             |
|---------------------|-----------------------------------------------------------------------------------------|
| **Quête**           | Objet principal qui contient un nom, une description, une icône et une liste de paliers |
| **Palier de Quête** | Niveau de progression avec un objectif et des récompenses                               |
| **Étape de Quête**  | Sous-objectifs optionnels au sein d'un palier                                           |
| **Récompenses**     | Objets ou argent attribués lorsqu'un palier est complété                                |
| **Progression**     | Système de suivi et sauvegarde de l'avancement des joueurs                              |

## Guide d'implémentation

### Créer une nouvelle quête

1. Créez une classe qui étend `Quest` :

```java
package fr.openmc.core.features.quests.quests;

import fr.openmc.core.features.quests.objects.Quest;
import fr.openmc.core.features.quests.objects.QuestTier;
import fr.openmc.core.features.quests.rewards.QuestMoneyReward;
import org.bukkit.Material;

public class MinerQuest extends Quest {

    public MinerQuest() {
        // Nom de la quête: String, description: String, icône: ItemStack ou Material, Action bar: boolean *facultatif*
        super("Mineur professionnel", "Miner {target} blocs", Material.DIAMOND_PICKAXE, false);

        this.addTiers(
            new QuestTier(10, new QuestMoneyReward(100)),
            new QuestTier(50, new QuestMoneyReward(500)),
            new QuestTier(100, new QuestMoneyReward(1000))
        );
    }
}
```

pour `l'action bar`, le boolean est facultatif, par défaut il est à `false`.\
Il permet d'afficher la progression de la quête dans la barre d'action du joueur, elle s'afficheras a chaque palier (50), pour éviter de spammer le joueur.

### Enregistrer une quête

Ajoutez votre quête au gestionnaire dans la méthode `loadDefaultQuests` :

```java
public void loadDefaultQuests() {
    this.registerQuests(
        new MinerQuest(),
        new FishingQuest(),
        // Autres quêtes...
    );
}
```

### Implementer une progression

1. Une progression unique (*1*):

```java
@EventHandler
public void onPlayerBreakBlock(BlockBreakEvent event) {
    if (event.getBlock().getType() == Material.DIAMOND_ORE) {
        // incrementer la progression de la quête de 1
        this.incrementProgress(event.getPlayer().getUniqueId());
    }
}
```

2. Une progression multiple (*n*):

```java
@EventHandler
public void onPlayerBreakBlock(FurnaceExtractEvent event) {
    if (event.getBlock().getType() == Material.DIAMOND_ORE) {
        if (event.getItemType().equals(Material.IRON_INGOT)) {
... (81 lines left)

📜-Les-Quêtes.md
7 KB
# Les réformes

## Table des matières

* [Vue d'ensemble](#vue-densemble)
* [Guide d'implémentation](#guide-dimplémentation)
  * [Créer une nouvelle Réforme](#créer-une-nouvelle-réforme)
  * Gérer les comportements d'une Réforme :
    * [Réforme Basique](#réforme-basique)
    * [Réforme Evenementiel](#réforme-événementielle)

## Vue d'ensemble

Le Système de Réformes permet d'implémenter de nouvelles façons de jouer et d'établir ses stratégies dans le jeu.

## Guide d'implémentation

### Créer une nouvelle Réforme

1. Aller dans l'enum `Perks` : Il vous suffit d'ajouter une nouvelle Réforme. **L'ID de la Réforme doit être unique à chaque Réforme !**

```java
NOM(
    id,
    nom,
    description,
    itemstack
    type de perk
    cooldown si PerksType.EVENT
)
```

id devra etre un int nom, un string description, une liste de components itemstack, un itemstack :

* ItemStack.of(Material)
* CustomItemRegistry.getByName("omc\_items:aywenite").getBest(), un CustomItem d'ItemAdder type de perk, PerkEvent donc soit un BASIC et EVENT

Exemple d'une Réforme basique :

```java
TNT_RAIN(
    16,
    "§e§lPluie de TNT",
    List.of(
        Component.text("§7Lorsque vous §3tapez un joueur§7, une tnt"),
        Component.

text("§7apparaitra au dessus de lui et §3explosera §7!"),
    ),
    ItemStack.of(Material.TNT),
    PerkType.BASIC,
    0
)
```

Exemple d'une Réforme événementielle :

```java
IDYLLIC_RAIN(
    14,
    "§e§lPluie idyllique",
    List.of(
        Component.text("§7Fait apparaître de l'§3Aywenite §7dans votre ville pendant§3 1 §7min. §8(Cooldown : 1j)")
    ),
    ItemStack.of(Material.GHAST_TEAR),
    PerkType.EVENT,
    24 * 60 * 60 * 1000L // 1 jour
),
```

### Gérer les comportements d'une Réforme :

#### Réforme Basique

1. Faites une classe dans `mayor.perks.basic`, vous pourrez implementer Listener si votre Réforme peut être activée lorsqu'une telle chose se passe
2. Utilisez `PerkManager.hasPerk(<City>.getMayor(), id)` afin de regarder si le Maire a choisit ce Perk et assurez vous que le Maire est dans sa phase d'application `MayorManager.getInstance().phaseMayor==2`

Exemple avec un Listener:

```java
public class AyweniterPerk implements Listener {

    private static final double DROP_CHANCE = 0.01; //1%
    private final Random random = new Random();

    @EventHandler
    public void onBlockBreak(BlockBreakEvent event) {
        Block block = event.getBlock();
        Player player = event.getPlayer();
        City playerCity = CityManager.getPlayerCity(player.getUniqueId());
        if (MayorManager.getInstance().phaseMayor==2) {
            if (!PerkManager.hasPerk(playerCity.getMayor(), Perks.AYWENITER.getId())) return;

            if (block.getType() == Material.STONE) {

                if (random.nextDouble() < DROP_CHANCE) {
                    ItemStack ayweniteItem = CustomItemRegistry.getByName("omc_items:aywenite").getBest();
                    ayweniteItem.setAmount(2);
                    player.getInventory().addItem(ayweniteItem);
                    player.playSound(player.getEyeLocation(), Sound.BLOCK_AMETHYST_BLOCK_RESONATE, 10.0F, 0.6F);
... (77 lines left)

🏦-Les-Réformes-des-Maires.md
7 KB
# Les Textes dans OpenMC

## Table des matières

* [Les Messages](#les-messages)
  * [Envoyer un message](#envoyer-un-message)

📦-Les-Textes.md
6 KB
# La base de données

## Table des matières

1. [L'ORM](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99L'ORM#lorm)
2. [Intégrer un manager avec ORMlite](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99L'ORM#integrer-un-manager-avec-ormlite)
   1. [Créer un objet à stocker](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99L'ORM#creer-un-objet-a-stocker)
   2. [Initialiser la table et le dao](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99L'ORM#initialiser-la-table-et-le-dao)
   3. [Utiliser le Dao](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99L'ORM#utiliser-le-dao)
3. [Bonnes pratiques](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99L'ORM#bonnes-pratiques)

## L'ORM

Le plugin **OpenMC** utilise l'ORM [**ORMLite**](https://ormlite.com/) pour communiquer plus facilement avec la base de donnés (dans notre cas **MySQL**). Un ORM c'est un **Object Relational Mapping**, soit un système qui permet de relier les tables et colonnes d'un schéma de DB traditionnel avec des objets **Java**. Ce guide vous expliquera les bases d'**ORMLite** et son intégration dans le plugin. Si vous voulez plus d'informations ou juste des docs plus détaillées du système, rendez-vous sur l'excellente [documentation officielle d'ORMLite](https://ormlite.com/javadoc/ormlite-core/doc-files/ormlite.html).

## Intégrer un manager avec **ORMLite**

Nous prendrons l'exemple des maires pour ce guide (soit les classes `Mayor` et `MayorManager`).

### Créer un objet à stocker

Avec **ORMLite** chaque table de la base de donnés est représentée par un objet **Java**.

Dans un premier temps, pour qu'un objet puisse être utilisé par **ORMLite** il lui faut un constructeur sans arguments avec une visibilité au niveau du package.

```java
class Mayor {
    Mayor() {
        // required for ORMLite
    }
}
```

Ensuite, il faut que la classe et ses membres soient annotés par les interfaces `@DatabaseTable` et `@DatabaseField`.

L'interface `@DatabaseTable` permet de configurer l'aspect général de la table. Il doit être placé sur la déclaration de la classe. Vous pouvez utiliser le paramètre `tableName` pour changer le nom de la table. Par défaut c'est le nom de la classe.

```java
@DatabaseTable(tableName = "mayors")
class Mayor {
    Mayor() {
        // required for ORMLite
    }
}
```

L'interface `@DatabaseField` permet de configurer les colonnes de la table. Pour qu'ils soient détectés, les membres doivent être annotés par cette interface. Si un membre n'est pas annoté, il ne sera pas sauvegardé dans la DB. Quelques paramètres utiles :

* `columnName` : Le nom de la colonne. Le nom du membre par défaut.
* `id` : Si ce membre est l'ID de la table. Peut être utilisé qu'une seule fois par table.
* `generatedId` : Si l'ID doit être généré automatiquement.
* `unique` : Si ce membre doit être unique.
* `canBeNull` : Si ce membre peut être nul. Utile pour le stockage d'`UUID`.
* `defaultValue` : La valeur par défaut de la colonne. Doit être un `String` même si la variable a un type différent (ex. `defaultValue = "0"`)

```java
@DatabaseTable(tableName = "mayors")
public class Mayor {
    @DatabaseField(id = true)
    private String city;
    @DatabaseField
    private UUID uuid;
    @DatabaseField(canBeNull = false)
    private String name;
    @DatabaseField
    private String mayorColor;
    @DatabaseField(canBeNull = false)
    private int idPerk1;
    @DatabaseField(canBeNull = false)
    private int idPerk2;
    @DatabaseField(canBeNull = false)
    private int idPerk3;
    @DatabaseField(canBeNull = false, columnName = "election_type")
    private String electionType;

    Mayor() {
        // required for ORMLite
    }
}
```

### Initialiser la table et le `DAO`

Par convention dans la codebase **OpenMC**, le base de donnés est initialisée par le `DatabaseManager` a travers une fonction `init_db`. Cette fonction doit créer la/les table(s) si elle(s) n'existe(nt) pas et initialiser le `DAO`. Le `Data Access Object` est l'objet qui permet d'interagir avec la table associée de la DB.

Le `Dao` doit être initialisé avec le type à stocker dans la DB et le type du membre annoté avec `id = true`. Si le type n'a pas d'ID, un type quelconque peut être utilisé.

{% hint style="warning" %}
Attention, si vous utilisez le `Dao` dans la fonction `init_db` cela risque de bloquer les unit tests (je pense que c'est un problème avec les driver `h2` mais je ne suis pas sûre).
{% endhint %}

```java
private static Dao<Mayor, String> mayorsDao;

public static void init_db(ConnectionSource connectionSource) throws SQLException {
    TableUtils.createTableIfNotExists(connectionSource, Mayor.class);
    mayorsDao = DaoManager.createDao(connectionSource, Mayor.class);
}
```

... (27 lines left)

⚙L'ORM.md
7 KB
![](https://github.com/ServerOpenMC/.github/blob/master/brandkit/logo.png)
![](https://github.com/ServerOpenMC/.github/blob/master/brandkit/logo_title.png)

### Description
***
Bienvenue sur la petite documentation d'OpenMC ! 
Vous y trouverez des tutoriels pour ceux qui veulent commencer.

👋 Pour ceux qui veulent commencer, il y a plusieurs tutoriels : 
1. [📥 Comment installer OpenMC ?](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9D%93-Comment-installer-OpenMC-%3F)
2. [📮 Comment Contribuer pour OpenMC ?](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9D%93-Comment-contribuer-pour-le-plugin%3F)
3. [❓ Comment faire une issue ?](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9D%93-Comment-faire-une-issue-%3F)

***
## Merci à tous les contributeurs !
Encore merci de votre contribution ❤️ 

<a href="https://github.com/ServerOpenMC/PluginV2/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ServerOpenMC/PluginV2" />
</a>

🏠-Page-Principale.md
1 KB
## 🏠 [Page Principale](https://github.com/ServerOpenMC/PluginV2/wiki)
## Le Github
* ### 📥 [Comment installer OpenMC ?](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9D%93-Comment-installer-OpenMC-%3F)
* ### 📮 [Comment contribuer ?](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9D%93-Comment-contribuer-pour-le-plugin%3F)
* ### ❓ [Comment faire une issue ?](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9D%93-Comment-faire-une-issue-%3F)
* ### ✍️️ [Conventions](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99-Les-Conventions)

## Les Systèmes Internes
* ### 📦 [Les Textes]()
* ### ⚙️ [L'ORM](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99L'ORM)
* ### 📚 [Les APIs]()
* ### 📜️ [Les Quêtes](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99Les-Qu%C3%AAtes)
* ### 🏦️ [Les Réformes](https://github.com/ServerOpenMC/PluginV2/wiki/%E2%9A%99Les-R%C3%A9formes-des-Maires)

_Sidebar.md
1 KB
iambibi_ [AWN],  — 16:02
sur comment installer openmc tu as juste tt delete la?
gab400 — 16:03
nan
iambibi_ [AWN],  — 16:03
nan mb
gab400 — 16:03
c les interets
que g delete
iambibi_ [AWN],  — 16:04
ok
﻿
# Les réformes

## Table des matières

* [Vue d'ensemble](#vue-densemble)
* [Guide d'implémentation](#guide-dimplémentation)
  * [Créer une nouvelle Réforme](#créer-une-nouvelle-réforme)
  * Gérer les comportements d'une Réforme :
    * [Réforme Basique](#réforme-basique)
    * [Réforme Evenementiel](#réforme-événementielle)

## Vue d'ensemble

Le Système de Réformes permet d'implémenter de nouvelles façons de jouer et d'établir ses stratégies dans le jeu.

## Guide d'implémentation

### Créer une nouvelle Réforme

1. Aller dans l'enum `Perks` : Il vous suffit d'ajouter une nouvelle Réforme. **L'ID de la Réforme doit être unique à chaque Réforme !**

```java
NOM(
    id,
    nom,
    description,
    itemstack
    type de perk
    cooldown si PerksType.EVENT
)
```

id devra etre un int nom, un string description, une liste de components itemstack, un itemstack :

* ItemStack.of(Material)
* CustomItemRegistry.getByName("omc\_items:aywenite").getBest(), un CustomItem d'ItemAdder type de perk, PerkEvent donc soit un BASIC et EVENT

Exemple d'une Réforme basique :

```java
TNT_RAIN(
    16,
    "§e§lPluie de TNT",
    List.of(
        Component.text("§7Lorsque vous §3tapez un joueur§7, une tnt"),
        Component.

text("§7apparaitra au dessus de lui et §3explosera §7!"),
    ),
    ItemStack.of(Material.TNT),
    PerkType.BASIC,
    0
)
```

Exemple d'une Réforme événementielle :

```java
IDYLLIC_RAIN(
    14,
    "§e§lPluie idyllique",
    List.of(
        Component.text("§7Fait apparaître de l'§3Aywenite §7dans votre ville pendant§3 1 §7min. §8(Cooldown : 1j)")
    ),
    ItemStack.of(Material.GHAST_TEAR),
    PerkType.EVENT,
    24 * 60 * 60 * 1000L // 1 jour
),
```

### Gérer les comportements d'une Réforme :

#### Réforme Basique

1. Faites une classe dans `mayor.perks.basic`, vous pourrez implementer Listener si votre Réforme peut être activée lorsqu'une telle chose se passe
2. Utilisez `PerkManager.hasPerk(<City>.getMayor(), id)` afin de regarder si le Maire a choisit ce Perk et assurez vous que le Maire est dans sa phase d'application `MayorManager.getInstance().phaseMayor==2`

Exemple avec un Listener:

```java
public class AyweniterPerk implements Listener {

    private static final double DROP_CHANCE = 0.01; //1%
    private final Random random = new Random();

    @EventHandler
    public void onBlockBreak(BlockBreakEvent event) {
        Block block = event.getBlock();
        Player player = event.getPlayer();
        City playerCity = CityManager.getPlayerCity(player.getUniqueId());
        if (MayorManager.getInstance().phaseMayor==2) {
            if (!PerkManager.hasPerk(playerCity.getMayor(), Perks.AYWENITER.getId())) return;

            if (block.getType() == Material.STONE) {

                if (random.nextDouble() < DROP_CHANCE) {
                    ItemStack ayweniteItem = CustomItemRegistry.getByName("omc_items:aywenite").getBest();
                    ayweniteItem.setAmount(2);
                    player.getInventory().addItem(ayweniteItem);
                    player.playSound(player.getEyeLocation(), Sound.BLOCK_AMETHYST_BLOCK_RESONATE, 10.0F, 0.6F);
                    MessagesManager.sendMessage(player, Component.text("§8§o*la bénédiction!*"), Prefix.MAYOR, MessageType.INFO, false);
                }
            }
        }
    }
}
```

Il est aussi autorisé d'implementer un comportement différent dans le code du plugin

Exemple de la modfication des Intérêts :

```java
import fr.openmc.core.features.city.mayor.perks.Perks; // Interests calculated as proportion not percentage (eg: 0.01 = 1%)

public double calculateCityInterest() {
    double interest = .01; // base interest is 1%

    if (MayorManager.getInstance().phaseMayor == 2) {
        if (PerkManager.hasPerk(getMayor(), Perks.BUISNESS_MAN.getId())) {
            interest = .03; // interest is 3% when perk Buisness Man actived
        }
    }

    return interest;
}
```

#### Réforme Événementielle

1. Faites une classe dans `mayor.perks.event`, vous pourrez mettre les méthodes qui sont concernées par votre Réforme Evenementielle.
2. Allez dans `city.menu.mayor.MayorLawMenu`, vous devrez ajouter la détection lorsque votre Réforme est activée par le Maire.

Exemple :

```java
else if (PerkManager.hasPerk(city.getMayor(),Perks.MILITARY_DISSUASION.getId())) {
    // Dissuasion Militaire (id : 13) - Perk Event
    for (UUID uuid : city.getMembers()) {
        Player member = Bukkit.getPlayer(uuid);

        if (member == null || !member.isOnline()) continue;

        MessagesManager.sendMessage(member, Component.text("Le §6Maire §fa déclenché la §eDissuasion Militaire §f!"), Prefix.MAYOR, MessageType.INFO, false);
    }

    MilitaryDissuasion.spawnIronMan(city, 10);
    DynamicCooldownManager.use(city.getUUID(), "city:military_dissuasion", 10 * 60 * 1000L); // 10 minutes
    
    DynamicCooldownManager.use(mayor.getUUID().toString(), "mayor:law-perk-event", PerkManager.getPerkEvent(mayor).getCooldown());

    new BukkitRunnable() {
        @Override
        public void run() {
            if (DynamicCooldownManager.isReady(city.getUUID(), "city:military_dissuasion")) {
                MilitaryDissuasion.clearCityGolems(city);
                this.cancel();
            }
        }
    }.runTaskTimer(OMCPlugin.getInstance(), 20L, 100L);
}
```

`DynamicCooldownManager.use(mayor.getUUID().toString(), "mayor:law-perk-event", PerkManager.getPerkEvent(mayor).getCooldown());` va donc appliquer le cooldown associé a la Réforme d'Event.

`MilitaryDissuasion.spawnIronMan(city, 10);` `DynamicCooldownManager.use(city.getUUID(), "city:military_dissuasion", 10 * 60 * 1000L); // 10 minutes` Les lignes ci dessus sont le corps de votre Réforme, ici on spawn 10 IronMan dans la ville. Et apres 10 minutes on les clear.

## Bonnes pratiques

1. **Nommage clair** : Utilisez des noms et descriptions explicites pour les Réformes
2. **Équilibrage de la Réforme** : Assurez-vous que la Réforme n'est pas trop puissante, ou trop forte comparé à une autre
3. **Documentation** : Commentez votre code pour faciliter la maintenance
4. **Style** : Essayez au maximum de vous brancher sur les mêmes couleurs utilisées

***

Développé par [iambibi\_](https://github.com/iambibi)