In the `project` folder you have an example setup. Basically, you need:
 - A `SteamAudioConfig` object in your scene
 - A `SteamAudioListener`, which you probably want to keep inside your `Camera3D`
 - `SteamAudioPlayer`s for each sound source that you want to use steam-audio on, each with a set sub_stream
   and with a `SteamAudioStream`
 - `SteamAudioGeometry` for each `MeshInstance3D` that you want to use for sound occlusion
