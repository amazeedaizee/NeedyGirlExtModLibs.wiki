This plugin focuses on adding custom animations, custom My Picture pictures, and custom audio files to the game.

There are three main classes that focus on each, in addition to two other classes that focus on helping with loading assets.

# Loading Assets: Addressables vs Asset Bundles for Animations/Sprites

Before loading in your assets to the game, you should consider _how_ you're going to load those assets. 

Relying on non-Addressable Asset Bundles in your mod can make your mod more user-friendly, as the user can simply place your mod in BepInEx's plugins folder, and be done with it. Just note that animations and sprites will load instantaneously, and might slightly use up more memory.

Addressables, on the other hand, can help a bit with performance, as the game only loads in animations and sprites when it needs to, though the user would have to drag your addressable asset bundles to the StreamingAssets folder in order for the game to see those assets. Using Addressables can also help your mod look more consistent with the game, as that is also how the game normally loads its own animations/sprites.

**Note: This doesn't include AudioClips, as those as loaded by the game locally, and not through Addressables.**

# WebCam Extender

This manager focuses on adding new animations for Ame/KAngel.

# Audio Extender

This manager focuses on adding new audio clips to the game.

# Picture Extender

This manager focuses on adding new pictures to My Pictures. If you want to add pictures to custom Jines, Tweets, etc, you have to add them to My Pictures first.

