This node makes [[SteamAudioServer]] tick. You must have one, and only one, instance of it in your scene if you'd like the extension to do anything. 

### Properties

 - `global_log_level` (enum debug|info|error) - the global log level for this extension. Setting it to a lower level will show more logs.
 - `scene_type` (enum default|embree) - the ray tracing implementation to use - see [IPLSceneType](https://valvesoftware.github.io/steam-audio/doc/capi/scene.html#_CPPv412IPLSceneType)
 - `hrtf_volume` (float) - see [IPLHRTFSettings.volume](https://valvesoftware.github.io/steam-audio/doc/capi/hrtf.html#_CPPv4N15IPLHRTFSettings6volumeE)
 - `max_reflection_duration` (float) - higher values will result in more realistic reflections, but this will impact performance - see [IPLSimulationSettings.maxDuration](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N21IPLSimulationSettings11maxDurationE)
 - `reflection_threads` (int) - see [IPLSimulationSettings.numThreads](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N21IPLSimulationSettings10numThreadsE)
 - `max_reflection_sources` (int) - see [IPLSimulationSettings.maxNumSources](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N21IPLSimulationSettings13maxNumSourcesE)
 - `num_diffuse_samples` (int) - see [IPLSimulationSettings.numDiffuseSamples](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N21IPLSimulationSettings17numDiffuseSamplesE)
 - `max_reflection_rays` (int) - overrides each source's max_reflection_rays setting - see [IPLSimulationSettings.maxNumRays](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N21IPLSimulationSettings10maxNumRaysE)
 - `max_occlusion_samples` (int) - see [IPLSimulationSettings.maxNumOcclusionSamples](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N21IPLSimulationSettings22maxNumOcclusionSamplesE)
 - `max_ambisonics_order` (int) - see [IPLSimulationSettings.maxOrder](https://valvesoftware.github.io/steam-audio/doc/capi/simulation.html#_CPPv4N21IPLSimulationSettings8maxOrderE)