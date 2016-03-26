Setting up a video source with playback controls is a bit more complex due to the additional operations. 

The following design is a suggestion. You should adapt it to your specific needs. 


***

# Setup

Add a string property **video** containing the relative path and the name of the video file to load.

To replace the current texture execute a Python Module controller: **video.setup**. This loads the video file and shows the first frame as texture.

![setup](https://raw.githubusercontent.com/BlenderMonster/DynamicTexture/sdk/src/doc/images/Video_setup.png)

After the setup was executed the video is ready to be shown. I recommend to switch to another state for


***

# Playing

The video source will be set to play mode _once_. It will automatically play the video forwards.

To reflect the ongoing video the texture needs to be refreshed at each single frame while the video source is playing.

![playing](https://raw.githubusercontent.com/BlenderMonster/DynamicTexture/sdk/src/doc/images/Video_playing.png)

While playing you can stop or pause the video source. 


***

# Pausing

The video source will be paused. That means the video will not continue to play forward. The texture does not need to be refreshed as the current image stays the same.

_![pausing](https://raw.githubusercontent.com/BlenderMonster/DynamicTexture/sdk/src/doc/images/Video_pausing.png)_

While paused the video source can be continued by playing. The video will continue from the frame it currently is.

# Stopping

The video source will be stopped (and the video will be rewind to the beginning). That means the video will not continue to play forward. The texture does not need to be refreshed as the current image stays the same.

_![pausing](https://raw.githubusercontent.com/BlenderMonster/DynamicTexture/sdk/src/doc/images/Video_stopping.png)_

While stopped the video source can be continued by playing. The video will continue from the first frame.
