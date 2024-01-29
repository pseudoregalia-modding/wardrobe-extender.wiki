Welcome to the wardrobe-extender wiki!

# How to create outfits for use with wardrobe-extender

To make custom outfits for Pseudoregalia, you must package them with Unreal Editor 5.1. 

In your Unreal project put your model in the `Content/Meshes/Characters` folder where the rest of Sybil's models would be located. Please don't replace anything since that's what this program wants to avoid. Package as you normally do and name your pak exactly what you named your mesh (this is used for display as well so a snake_case scheme is suggested since underscores are replaced with spaces by the program)

### Section 1: Ripping

1. Unpak pseudoregalia-Windows.pak using **umodel_materials_ue5.exe** or [FModel](https://fmodel.app/) ([GitHub](https://fmodel.app/github)) and export the character skeleton/mesh for the outfit you want to modify. For example, if you want to modify Sybil's starting model, the skeletal mesh for that would be at `/Game/Meshes/Characters/dreamLady_Min.uasset`.
    1. When using FModel, make sure to set the Unreal Engine version in Settings > UE Versions to 5.1 (GAME_UE5_1 (536870928))
1. Open Blender, go to World Settings, and change Unit measurements to Metric with a scale of 0.01 (centimeters).
    1. In Blender 3.6, this is in the toolbar on the right, under the Scene icon.
1. Use [matyalatte's](https://github.com/matyalatte/blender3d_import_psk_psa) or [DarklightGames'](https://github.com/DarklightGames/io_scene_psk_psa/releases) Blender plugin to import the PSK.
    1. Notes on using matyalatte's plugin:
        1. Uncheck Scale Down
        1. Warning: do not check Reorient Bones, this can screw up the skeleton.
        1. Crashes in Blender 3.6 when you switch to Modeling mode
        1. Works on Blender 2.93
    1. Notes on using DarklightGames' plugin:
        1. Works on Blender 3.6

### Section 2: Modeling

At this point you can modify the mesh as you see fit.

Here are some tips:

1. Textures are not automatically imported with the skeletal mesh. If you want to start with the original texture (rather than making your own from scratch), you will have to manually export the textures from the game and import them into Blender to see them on the model. Sybil's body texture can be found at `Content/MatTex/Textures/Characters/playerTexTemp.uasset` and her face texture can be found at `Content/MatTex/Materials/Characters/sybilFaceTextures.uasset`.
    1. Once you have these exported to PNG or TGA or something, they are ready to import into Blender. For Blender 3.6, go into the Shading tab, select the mesh, and you should see a node graph in the bottom. You can cycle through the different material slots (for Sybil, there are 4: eyes, mouth, body, hands/feet). To import the appropriate texture, drag off the Base Color input on the Principled BSDF node and search for the Image Texture node. Once created, click Open in the Image Texture node and browse to the textures you ripped from the game.

When you're ready to package your outfit to load into the game, export your finished model to FBX. It's a good idea to make sure you have the entire pipeline down before you put a lot of work into your model, so feel free to move on to the next section even if you're not done modeling. You can always come back and finish your model later.

### Section 3: Creating an Unreal Project and Packaging
1. Create a new unreal project for your mod.

**Note:** Because of chunking, the project **must** be named `pseudoregalia`!

2. Since game has Serialization disabled, go to your project folder. Under `<project>/Config/` open `DefaultEngine.ini` and add the following to the top:
```
[Core.System]
CanUseUnversionedPropertySerialization=False
```
3. Launch your project and go to Edit > Project Settings > Packaging. **Uncheck** `Use Io Store` and **check** `Generate Chunks`.

![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/8075b6d1-6ea1-4e07-9586-5d139659e93d)

4. While you're in these settings you definitely want to uncheck the setting `Share Material Shader Code`, if you have this checked you might run into materials/textures being pitch black for no apparent reason. Do not have this checked especially if you'll have your own Material Instances of "dummy" Materials!
![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/372cdc16-3b95-436b-9d11-80b51ec16390)

Still in the Packaging section of Project settings, unfold the "Advanced" section right before the "Project" section. Here you should find the option _"Cook everything in the project content directory (ignore list of maps below)"_ and check it.

![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/6738af1f-28ab-4062-ab7d-a7dd80e8331b)

5. To recap: (you can also use the "search" box in the settings window to find options faster)
 - `Use Io Store` = Unchecked 🟥 
 - `Generate Chunks` = Checked ✅ 
 - `Cook everything in the project content directory ...` = Checked ✅ 
 - `Share Material Shader Code` = Unchecked 🟥 

### Section 4: Importing your Assets and setting them up

1. Import your custom mesh to `Content/Meshes/Characters` inside the project.
2. For the materials that were carried over from your Import/Export, rename them to their respective names in the game and create Material Instances. Link these new instances to their proper slots.
3. Recreate the game's original asset file structure. Ensure dependencies and their instances match the file locations found in game.

This could look something like this, but only recreate the folders that you need.

![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/76533500-9c68-4386-ac9d-5a844db63a48)

4. Under the Content folder, right-click and create a new `Data Asset` (found under Miscellaneous). Select `PrimaryAssetLabel`.
5. Rename the new Data Asset whatever you want, but preferably the mod name.
6. Change Chunk ID to anything 1 or higher, same for Priority.

![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/380aee6f-98e9-4278-8ce1-0c7a60ec45fb)

7. Under `Explicit Assets`, add the mesh skeleton that you edited. Exclude any extra skeletons unless you edited the base skeleton.
8. At the top, select **Platforms > Windows > Package Project**.

![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/65048b1a-73f5-4fc0-bc32-24b787d30ea3)

### Section 4: Uploading to the Game

Ideally, your project will have two `*.pak` files in the `<project>/Windows/<project>/Content/Paks` folder. 
Chunk0 is usually the starter content made when you created your project. 
The other chunk will be whatever ChunkID you assigned in your Data Asset.

![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/f851c8cb-734d-4c7f-bd5d-3767a473d289)

1. Go to the game's Content/Paks folder and create a new folder called `outfits` or run wardrobe-extender.exe at least once. This should be in the same place as the game's file `pseudoregalia-Windows.pak` is located, e.g. `C:\Program Files (x86)\Steam\steamapps\common\Pseudoregalia\pseudoregalia\Content\Paks\`

![image](https://github.com/pseudoregalia-modding/wardrobe-extender/assets/1682215/c00a00aa-2542-4476-b9e5-af8932ee5717)

2. Take your custom .pak (e.g. `pakchunk1337-Windows.pak` in this example) and add it to the `outfits` subfolder. 

**Note:** You should never be copying over the "zero" chunk, i.e. `pakchunk0-Windows.pak`! If you only get that, something is likely wrong with your Data Asset. Try setting it to "Label Assets in my Directory" and putting it in the same place as the outfit assets in your project.
If you **don't** get anything that resembles these "pakchunk" files in your `.../Content/Paks/` output, check your project settings again.

3. Run wardrobe-extender.exe again.
4. Launch the game and verify it works.
