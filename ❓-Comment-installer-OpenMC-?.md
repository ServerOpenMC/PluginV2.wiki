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

⚠️ La fonctionnalité de lancer OpenMC sans les dépendances est expérimentale ! Il peut y avoir des erreurs dans le lancement ! Si c'est le cas, faites nous le savoir

**3️⃣ Etape 3 : Lancer le .jar du serveur**
Vous devrez donc lancer votre serveur via le paper.jar que vous avez téléchargé précédemment. N'oubliez pas d'accepter l'eula de Mojang.
Ensuite il vous manquera plus qu'à faire une installation basique en pensant à mettre les plugins dans le dossier "plugins" préalablement généré.

**4️⃣ Étape 4 : Connecter une base de données**
Vous devez connecter une base de données MySQL au plugin. Pour cela, créez une DB que vous pouvez nommer "openmc", changez la config (plugins/OpenMC/config.yml) pour y insérer l'url de votre DB.

### ❔ Des questions ou des difficultés ?
On vous invite donc à aller sur le [serveur discord](https://discord.gg/aywen-communaute-1161296442577653802) dans le salon taverne-devs-3d