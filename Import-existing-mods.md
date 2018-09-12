Before you import an existing mod, make sure you have installed the extension and the [companion application](https://github.com/nicollasricas/vscode-witcherscript-companion/releases).

Steps
1. Create an empty directory with your mod name
2. Create an empty file "witcher.package.json" inside that directory.
3. Create an empty directory with your mod name inside the directory created in step 1.
4. Create two directories "scripts" and "content" inside the directory created in step 3.
5. Move the respective files to their desired path, scripts should be put inside the scripts directory, textures, meshes and XML files inside the content directory, from there use these paths as a base for everything.
   E.g:
   * "content directory/gameplay/abilities/geralt_skills.xml"
   * "scripts directory/game/player/r4Player.ws"
6. Open the folder created in step 1 with VS Code and edit the "witcher.package.json" like the image above:

![Import mod 1 image](https://raw.githubusercontent.com/nicollasricas/vscode-witcherscript/master/docs/wiki/images/importmod1.png)

**The mod.name should be the same name used to create the mod directory.**