Welcome to the DynamicTexture wiki!

Dynamic Texture provides BGE callable functions for to configure and process VideoTexture within the Blender Game engine.

It supports:
* Creating sources to replace a texture:
    - image files
    - video files (including playback operations)
        + play
        + pause
        + stop
        + evaluation if video ended
    - camera render
    - (experimental) ImageBuff (on the fly generated image data)
* Adding Filters to sources:
    - BlueScreen filter
    - Normal Filter
    - Multiple Filters (not all combinations are supported by VideoTexture)

![](https://github.com/BlenderMonster/DynamicTexture/blob/862048e9f411f31557112e0f9835b21617111a7d/src/doc/images/ScreenShoot_2.0.png?raw=true)

Dynamic Texture is setup by game properties and Python Module controller calls.

# Requirements

* Blender 2.7* or above
* [MBGE](https://github.com/BlenderMonster/MBGE) in the Python search path