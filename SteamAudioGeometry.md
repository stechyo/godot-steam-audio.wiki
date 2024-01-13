This node will attempt to get a mesh from its parent at `_ready()` and add it to the internal SteamAudio [scene](https://valvesoftware.github.io/steam-audio/doc/capi/scene.html#_CPPv48IPLScene). Adding a node after the game has started probably works, but it is not supported. The only configurable property in this node is its [[SteamAudioMaterial]]. It is pointless to move this node's transform at runtime, since by then it has already created a static mesh and sent it off to SteamAudio.

This node can extract meshes from the following nodes:
 - `MeshInstance3D`
 - `CollisionShape3D` **if its shape is one of**:
   - `BoxShape3D`
   - `CylinderShape3D`
   - `CapsuleShape3D`
   - `SphereShape3D`
   - `ConcavePolygonShape3D`