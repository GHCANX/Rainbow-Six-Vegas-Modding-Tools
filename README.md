# Rainbow Six Vegas Modding Tools

**Vegas 2 Model Tool** exports 3D models from Rainbow Six Vegas 2 and Vegas 1 (PC), so you can edit them in Maya or Blender and put them back into the game with your own textures. It is a single app for Windows and Linux. You don't need Python or a terminal.

**[Download the latest version](https://github.com/GHCANX/Rainbow-Six-Vegas-Modding-Tools/releases/latest)** · [Change notes of every version](https://github.com/GHCANX/Rainbow-Six-Vegas-Modding-Tools/releases)

## What it does

- Shows any model in 3D, with its textures, skeleton, collision, and the animations, sounds and effects linked to it.
- Shows what the game can attach to a weapon, such as its magazine, scopes and suppressor.
- Compares your own model with the original, side by side or laid over each other, before you install it.
- Exports props, weapons and characters as `.fbx` for Maya or `.glb` for Blender.
- Puts your own props and weapons into the game, with your own textures, and animations you changed.
- Keeps the original game files, and restores them with one button.

| | Vegas 2 | Vegas 1 |
| --- | --- | --- |
| Export props, weapons and characters | Yes | Yes, but weapons and characters are nearly untested |
| Replace a weapon | Yes, seen working in the game | Tested on game files only |
| Replace a prop | Tested on game files only | Tested on game files only |
| Replace an animation | Tested on game files only | Tested on game files only |
| Replace characters, or models inside a map | No | No |

You need your own copy of the game. No game files are included here.

## Install

- **Windows:** download `Vegas2ModelTool-windows.exe` and open it. If Windows warns that it doesn't know the app, choose More info > Run anyway.
- **Linux:** download `Vegas2ModelTool-linux.tar.gz`, extract it, and open `Vegas2ModelTool`. It needs a 64-bit system from 2022 or later, such as Debian 12 or Ubuntu 22.04.

The app updates itself. It looks for a new version when you open it, and switches to it when you close it or choose **Restart to update**. From version 1.4.0 or older, download the latest version by hand once.

## Replace a model

1. **Choose the game.** The app finds Steam installs. For others, choose the folder that contains `KellerGame`.
2. **Export.** Find a model with the search box, set Format to FBX or GLB in the Export tab, and choose Export model.
3. **Edit it, or make your own** with the same position, size and direction as the original.
   - For your own textures, give the material a **new name** and connect your images to it: colour, and if you have them, normal, specular and glow.
   - To keep the game's textures, keep the original material and its name.
4. **Save it** from [Maya](#save-from-maya) or [Blender](#save-from-blender).
5. **Install it.** Open the Install tab, select the game model, and drop your file on the window. Choose Compare to see it beside the original. Close the game, then choose Install in game.

Everything you want in the game must be in the app's list, because each install starts from the original files.

**To undo**, choose Restore original game. The app keeps each original beside the changed file, with `.original` added to its name. Don't delete those.

Use changed models offline or in private matches.

### Save from Maya

1. Use a Phong or Blinn material, with the colour image on Color, the normal map on Bump Mapping (Use As: Tangent Space Normals), and specular and glow images on Specular Color and Incandescence.
2. Select your model. For a weapon, select its joints too.
3. Choose File > Export Selection with the file type FBX export, and set:

| Option | Set it to |
| --- | --- |
| Smoothing Groups | On |
| Smooth Mesh | Off |
| Animation, and in it Deformed Models > Skins | On for a skinned weapon |
| Input Connections | On for a skinned weapon |
| **Embed Media** | **On**, to put the textures inside the file |

If you edited an original weapon, don't delete its history before you export, because that removes the skinning.

### Save from Blender

1. Connect your images to the Principled BSDF: Base Color, Normal (through a Normal Map node), Specular Tint and Emission Color.
2. Choose File > Export > glTF 2.0. Set Format to glTF Binary (.glb), tick Apply Modifiers, and leave Compression off.

### Weapons

Every part must follow a bone of the original weapon, so keep the bones and their names. Skin the part to a bone, put it under its joint in Maya, or name the object after its bone in Blender. Otherwise the app gives the part the bones of the nearest original parts, and tells you so.

### Limits

- 65,535 vertices per model, counting extra ones at UV seams and hard edges.
- Textures are resized to powers of two, up to 2048 pixels.
- Roughness, metalness and transparency aren't used.

## If something goes wrong

Choose Show details at the bottom right of the app. If a model can't be used, nothing in the game is changed.

| Problem | What to do |
| --- | --- |
| Your textures don't show in the game | Give the material a new name |
| `texture ... was not found` | Export again with Embed Media on |
| `no permission to use` | Close the game, then try again |
| The app can't write to its own folder | Move it to a folder of your own, such as Documents |
| The game crashes with your weapon | Update the app, install the weapon again, or restore the original game |

To report a problem, [open an issue](https://github.com/GHCANX/Rainbow-Six-Vegas-Modding-Tools/issues) with the text you see there. Remove anything personal, such as your user name in a folder path. Don't attach game files.

## About

This is an unofficial fan project. It isn't made or supported by Ubisoft. Rainbow Six and the games belong to Ubisoft.

The app is built with [Python](https://www.python.org/), [Qt for Python](https://doc.qt.io/qtforpython-6/) (used under the LGPL), [NumPy](https://numpy.org/), [Pillow](https://python-pillow.org/), [ufbx](https://github.com/ufbx/ufbx) and [certifi](https://github.com/certifi/python-certifi), and packed with [PyInstaller](https://pyinstaller.org/).
