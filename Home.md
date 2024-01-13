_**This wiki is in progress. Links may lead nowhere.**_

[godot-steam-audio](https://github.com/stechyo/godot-steam-audio) is a Godot 4.2 extension that integrates the [steam-audio](https://valvesoftware.github.io/steam-audio/) library, allowing for immersive spatial audio effects such as occlusion and reverb.

### Features

The extension is in a pre-alpha stage as of [v0.0.6](https://github.com/stechyo/godot-steam-audio/releases/tag/0.0.6). This release is stable and polished enough that the next one should be v0.1.0 and going from pre-alpha to alpha. Windows and Linux are supported, and macOS probably works. Crashes should now be rare at runtime, but your usecase for the extension may not be known by the developer. If so, please [open an issue](https://github.com/stechyo/godot-steam-audio/issues/new/choose). It is genuinely appreciated. The project currently supports these features:

 - Ambisonics
 - Distance attenuation
 - Sound occlusion and transmission
 - Real-time raycasted reflections (reverb)
 - Static geometry for occlusion/transmission/reflection

There are more features that Valve's steam-audio library supports, and [some of them](https://github.com/stechyo/godot-steam-audio/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement) are already being planned for future releases.

### Getting started

Check [Installation]() for how to install the extension, and [Contributing]() if you want to improve it.

### Acknowledgements

godot-steam-audio is developed by [stechyo](https://github.com/stechyo). [<img src="https://github.com/gauravghongde/social-icons/blob/master/SVG/Color/Twitter.svg" width=14/>](https://twitter.com/stechyo_) [<img src="https://github.com/gauravghongde/social-icons/blob/master/SVG/Color/Youtube.svg" width=14/>](https://www.youtube.com/@Stechyo/)
Check the [contributors](https://github.com/stechyo/godot-steam-audio/graphs/contributors) for other authors.

godot-steam-audio uses the Steam® Audio SDK. Steam® is a trademark or registered trademark of Valve
Corporation in the United States of America and elsewhere.
Steam® Audio, Copyright 2017 – present, Valve Corp. All rights reserved.

Vespergamedev's [GDNative module](https://github.com/vespergamedev/godot_steamaudio) was helpful in guiding the development of this extension

The icons for the SteamAudio nodes are from Godot, with color changes that match one of the colors in
the Steam Deck OLED page. These are MIT-licensed, so they are Copyright (c) 2014-present Godot Engine
contributors.

### Index
#### Getting Started
 - [Installation]()
 - [Project setup]()
#### Development
 - [Contributing]()
 - [Architecture]()
#### API
 - [SteamAudioServer]()
 - [SteamAudioConfig]()
 - [SteamAudioListener]()
 - [SteamAudioPlayer]()
 - [SteamAudioStream]()
 - [SteamAudioStreamPlayback]()
 - [SteamAudioGeometry]()
 - [SteamAudioMaterial]()