This plugin focuses on adding custom animations, custom My Picture pictures, and custom audio files to the game.

There are three main classes that focus on each, in addition to two other classes that focus on helping with loading assets.

# Loading Assets: Addressables and Asset Bundles 

There's two classes that might help with loading assets into the game, Addressable Extender and Asset Bundle Loader.

## Addressable Extender

Right now all that Addressable Extender can offer is uploading a secondary Addressable catalog to the game. When it comes to Animation Clips for the webcam/streaming, and sprites used for My Pictures, the game use its own implementation of Addressables to load and unload those assets. The game doesn't do the same for Audio Clips; for those the game loads them locally. 

Right now this plugin doesn't include unloading unused custom Audio Clips using Addressables in the game.

## Asset Bundle Loader

Asset Bundle Loader helps with loading in specific assets from your asset bundle into the game. At least in the plugin code it places any relevant assets into specific Lists, where it stores them for later use, then unloads any assets that aren't placed in Lists (with the exception of Sprites referenced by Animation Clips.)

# WebCam Extender

This manager focuses on adding new animations for Ame/KAngel.

# Audio Extender

This manager focuses on adding new audio clips to the game.

# Picture Extender

This manager focuses on adding new pictures to My Pictures. If you want to add pictures to custom Jines, Tweets, etc, you have to add them to My Pictures first.

