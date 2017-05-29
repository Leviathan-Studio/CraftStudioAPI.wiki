Nous allons voir comment simplement ajouter l'API et ainsi l'utiliser pour votre projet

***

## Utilisation du build.gradle

Ajoutez ces lignes dans le build.gradle:

```gradle
repositories {
    maven {
        name = "leviathan"
        url = "http://maven.leviathan-studio.com/artifactory/leviathan/"
    }
}

dependencies {
   compile 'com.leviathanstudio.:CraftStudio:[API-VERSION]-mc[MINECRAFT-VERSION]:dev'
}
```

Puis changez deux paramètres:

`[API-VERSION]` par la version de l'API (Ex: `0.1.42`)<br>
`[MINECRAFT-VERSION]` par la version de Minecraft, (Ex: `1.11.2`)

Vous devriez avoir: `com.leviathanstudio:CraftStudio:0.1.42-mc1.11.2-beta`

Pas de panique vous pourrez retrouver la liste des versions [ICI](http://maven.leviathan-studio.com/artifactory/leviathan/com/leviathanstudio/CraftStudio/)

Une fois ces lignes ajoutées, lancez simplement un `gradlew setupDecompWorkspace` suivit de `gradlew eclipse`

_Vous voilà prêt pour démarrer votre projet !_

## Ajouter manuellement l'API

Commencez par vous rendre dans les `paramètres` de votre workspace

![](http://i.leviathan-studio.com/amateis/2017-05-29_19-22-15.png)

Rendez vous ensuite dans `Java Build Path` puis `Libraries` et enfin cliquez sur `Add External JARS...`

![](http://i.leviathan-studio.com/amateis/eclipse_2017-05-29_19-26-15.png)

Sélectionnez ensuite **le jar `dev`** que vous avez téléchargé dans la partie [`Release`](https://github.com/Leviathan-Studio/CraftStudioAPI/releases) du Github

_Vous voilà prêt pour démarrer votre projet !_