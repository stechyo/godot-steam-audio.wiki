This node's transform is used for simulating the listener's transform in the SteamAudio simulation. You'll likely want to have this as a child of your `Camera3D`. 

### Properties
 - `reflection_duration` (float) - may be overriden by [[SteamAudioConfig]] - see [IPLSimulationSharedInputs.duration](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N25IPLSimulationSharedInputs8durationE)
 - `irradiance_min_distance` (float) - see [IPLSimulationSharedInputs.irradianceMinDistance](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N25IPLSimulationSharedInputs21irradianceMinDistanceE)
 - `reflection_rays` (int) - may be overriden by [[SteamAudioConfig]] - see [IPLSimulationSharedInputs.numRays](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N25IPLSimulationSharedInputs7numRaysE)
 - `reflection_bounces` (int) - see [IPLSimulationSharedInputs.numBounces](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N25IPLSimulationSharedInputs10numBouncesE)
 - `reflection_ambisonics_order` (int) - may be overriden by [[SteamAudioConfig]] - see [IPLSimulationSharedInputs.order](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N25IPLSimulationSharedInputs5orderE)