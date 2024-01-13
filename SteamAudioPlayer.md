This player's transform is used as the audio source transform in the SteamAudio simulation.

### Properties
 - `sub_stream` (AudioStream) - **will be removed in 0.1.0** but for now you should use it instead of `AudioStreamPlayer3D.stream`. Assign to this stream the audio you want to play (e.g. an AudioStreamMP3 from an MP3 file). Setting this at runtime is not going to work the way you expect - see [[SteamAudioStreamPlayback]]
 - `distance_attenuation` (bool) - whether SteamAudio distance attenuation is enabled. Keep in mind that this is disabled by default, and enabling it will disable Godot's built-in attenuation, which you can only re-enable when you disable this
 - `min_attenuation_distance` - see [IPLDistanceAttenuationModel.minDistance](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N27IPLDistanceAttenuationModel11minDistanceE), and note the distance attenuation type in godot-steam-audio is always `IPL_DISTANCEATTENUATIONTYPE_INVERSEDISTANCE`
 - `occlusion` (bool) - whether SteamAudio occlusion and transmission is enabled
 - `occlusion_radius` (float) - see [IPLSimulationInputs.occlusionRadius](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N19IPLSimulationInputs15occlusionRadiusE)
 - `occlusion_samples` (int) - see [IPLSimulationInputs.numOcclusionSamples](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N19IPLSimulationInputs19numOcclusionSamplesE)
 - `transmission_rays` (int) see [IPLSimulationInputs.numTransmissionRays](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N19IPLSimulationInputs19numTransmissionRaysE)
- `ambisonics` (bool) - whether SteamAudio ambisonics is on
- `ambisonics_order` (int) - see [IPLAmbisonicsEncodeEffectParams.order](https://valvesoftware.github.io/steam-audio/doc/capi/ambisonics-encode-effect.html#_CPPv4N31IPLAmbisonicsEncodeEffectParams5orderE)
- `reflection` (bool) - whether SteamAudio reflection is on.
- `max_reflection_distance` (float) - the maximum distance from the listener at which reflection simulation is run for this audio source. Keep in mind that **this does not disable reflection** if it has already been simulated, it just doesn't update the effect.