# How to install DynamicTexture into an own Project?

Basically you need to ensure DynamicTexture and it's dependencies are in the python search path.

To do so I suggest to install the [PythonFolderLinkerAddon](https://github.com/BlenderMonster/PythonFolderLinkerAddon) into your Blender. You do not need it can help you organizing your Python search path.

## Create your own project
How you organize your project is up to you. You should be able to easily adopt this manual to your project setup. This guide uses following structure:

    project
        libraries
        src
            main
                blender
                    DynamicTextureDemo 2.0.blend
                asset
                    image
                        colorGrid.png
                        MonsterScripts.png
                    video
                        Catburglar.avi

(Coming soon:) I published the structure and files as GIT repository for your reference. You can clone or download the [demo branch](https://github.com/BlenderMonster/DynamicTexture/tree/demo).

## Adding DynamicTexture

You want to add Dynamic Texture. You copy/clone it to folder `project/libraries`. When using git you can create a submodule as `libraries/DynamicTexture`.

    git submodule add https://github.com/BlenderMonster/DynamicTexture.git libraries/DynamicTexture

(There are alternative ways to get a copy of DynamicTexture to this folder).

## Adding MBGE

DynamicTexture requires MBGE to run. So we cope/clone MBGE  to folder `project/libraries`. When using git you can create a submodule as `libraries/MBGE`.

    git submodule add https://github.com/BlenderMonster/MBGE.git libraries/MBGE

(There are alternative ways to get a copy of MBGE to this folder).

You libraries folder should look like this right now:

    project
        libraries
            DynamicTexture
                camera.py
                ...
                LinkedPythonFolder.blend
                ...
            MBGE
                LinkedPythonFolder.blend
                ...
        src
            ...


## Get the libraries into the Python search path

Be aware you need this step on each single blend file that uses DynamicTexture.

Just now we have one blend file only. Open `\src\main\blender\DynamicTextureDemo 2.0.blend` (or your blend file).

We need to link two other blend files into this one. It does not matter if the link is within the current scene or not as long as it is linked. 

### Manual linking

 * open `File/Link` 
 * navigate to `\libraries\DynamicTexture\LinkedPythonFolder.blend\Group\`
 * select `LinkedPythonFolder` and Link from Library

 * open `File/Link` 
 * navigate to `\libraries\MBGE\LinkedPythonFolder.blend\Group\`
 * select `LinkedPythonFolder` and Link from Library

Be aware when you move or rename the project or the libraries you need to update the paths to this libraries. Otherwise Blender will not find them when loading this blend.

**Hint:** before publishing your game ensure you made all paths relative with `File/External Data/Make All Paths Relative`. This way the end user does not need to reflect your local folder structure (which typically does not match).

### Linking with [PythonFolderLinkerAddon](https://github.com/BlenderMonster/PythonFolderLinkerAddon)

 * One time action: install [PythonFolderLinkerAddon](https://github.com/BlenderMonster/PythonFolderLinkerAddon)
 * activate the addon Game Engine: Python Folder Linker

 * go to `Properties/Scene`
 * in panel `Linked Python Search Paths` click on the folder button
 * navigate to `project/libraries` and Accept 
 * press the Refresh button
 * you should now see DynamicTexture and MBGE appear in the below list
 * check both of them (You get to linking empties in layer 20)

## Using Dynamic Texture

Now you have DynamicTexture in your Python search path. This means you can use it.

For demonstration we here are some samples:

### Load image on keypress

Ensure your object has a material and a texture and is unwrapped (edit mode + <kbd>u</kbd>). En sure the view is in texture or material mode.

 * add a keyboard sensor sensing for <space>
 * connect with a Python controller in Module mode with `image.setup`
 * add a property called `image` of type `String` with value `../asset/image/colorGrid.png`
 * start the game and press <kbd>space</kbd>

### More usecases 
 * [Setup Image](https://github.com/BlenderMonster/DynamicTexture/wiki/Setup---Image)
 * [Setup Video](https://github.com/BlenderMonster/DynamicTexture/wiki/Setup-video)
 * the demo file from github