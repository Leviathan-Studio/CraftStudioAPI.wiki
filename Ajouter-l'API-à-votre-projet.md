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
   compile 'com.leviathanstudio:CraftStudio:[API-VERSION]-mc[MINECRAFT-VERSION][-beta]:dev'
}
```

Puis changez deux paramètres:

`[API-VERSION]` par la version de l'API (Ex: `0.3.0.86`)<br>
`[MINECRAFT-VERSION]` par la version de Minecraft, (Ex: `1.11.2`)<br>
`[-beta]` à ajouter si vous utiliser une version beta.

Vous devriez avoir: `com.leviathanstudio:CraftStudio:0.3.0.86-mc1.11.2-beta`

Pas de panique vous pourrez retrouver la liste des versions [ICI](https://github.com/Leviathan-Studio/CraftStudioAPI/releases) ou directement sur le [maven](http://maven.leviathan-studio.com/artifactory/leviathan/com/leviathanstudio/CraftStudio/)

Une fois ces lignes ajoutées, lancez simplement un `gradlew setupDecompWorkspace` suivit de `gradlew eclipse`

_Vous voilà prêt pour démarrer votre projet !_