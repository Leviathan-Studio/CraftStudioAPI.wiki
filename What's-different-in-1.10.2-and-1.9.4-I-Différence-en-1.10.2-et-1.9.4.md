## [EN] Difference in 1.10.2
Well for you, nothing :D <br>
But you can see the changes in the code [here](https://github.com/Leviathan-Studio/CraftStudioAPI/compare/master...master1.10.2).

## [EN] Difference in 1.9.4
The only difference is on the registration system, as `RegistryEvent` doesn't exist yet, you must register models and animations in the `preInit()` of the game.<br>
There are two important things to remember:
* You must register _**models before animations**_ or the game **will crash**.
* You must put `dependencies = "required-after:craftstudioapi"` in your @Mod annotation of your main class or the game *may* crash.

[Here is an example ;)](https://github.com/Leviathan-Studio/CraftStudioAPI/tree/version/1.9.4/src/mod/java/com/leviathanstudio/test).<br>
If you can see the changes in the code [here](https://github.com/Leviathan-Studio/CraftStudioAPI/compare/master...master1.9.4).

## [FR] Différence en 1.10.2
Et bien, rien du tout coté utilisateur :D <br>
Vous pouvez voir les changement dans le code [ici](https://github.com/Leviathan-Studio/CraftStudioAPI/compare/master...master1.10.2).

## [FR] Différence en 1.9.4
La seule différence est au niveau de l'enregistrement des modèles et animations, comme les `RegistryEvent` n'éxistent pas encore, il les enregistrer dans le `preInit()` du jeu.<br>
Il y a deux points auquels il faut faire attention:
* Vous devez enregistrer _**les modèles avant les animations**_ ou le jeu **crashera**.
* Vous devez mettre `dependencies = "required-after:craftstudioapi"` dans l'annotations @Mod de votre classe principale ou le jeu *pourrait* crasher.

[Voila un petit exemple](https://github.com/Leviathan-Studio/CraftStudioAPI/tree/version/1.9.4/src/mod/java/com/leviathanstudio/test).<br>
Vous pouvez voir les changement dans le code [ici](https://github.com/Leviathan-Studio/CraftStudioAPI/compare/master...master1.9.4).