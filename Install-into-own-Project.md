# How to install DynamicTexture into an own Project?

Basically you need to ensure DynamicTexture and it's dependencies are in the python search path.

To do so I suggest to install the [PythonFolderLinkerAddon](https://github.com/BlenderMonster/PythonFolderLinkerAddon)into your Blender. You do not need it can help you organizing your Python search path.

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

(Coming soon:) I published that as GIT repository for your reference. You can clone or download the demo project.

## Adding DynamicTexture

You want to add Dynamic Texture. You copy/clone it to folder `project/libraries`. When using git you can create a submodule as `libraries/DynamicTexture`.

    git submodule https://github.com/BlenderMonster/DynamicTexture.git libraries/DynamicTexture

(There are alternative ways to get a copy of DynamicTexture to this folder).

## Adding MBGE

DynamicTexture requires MBGE to run. So we cope/clone MBGE  to folder `project/libraries`. When using git you can create a submodule as `libraries/MBGE`.

    git submodule https://github.com/BlenderMonster/MBGE.git libraries/MBGE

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

