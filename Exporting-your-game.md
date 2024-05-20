To export anything in Godot, you need a release template. **Don't use the official templates** as, much like the engine itself, they're incompatible with this extension. Use the templates from the same [place](https://github.com/stechyo/godot/releases/tag/4.2.2-stable-steam-audio) you likely got the custom editor, or build them yourself:

```
scons platform=<platform> target=template_debug
scons platform=<platform> target=template_release
```

When exporting, you'll want to select the custom templates that you've downloaded/built:
![export](https://github.com/stechyo/godot-steam-audio/assets/152741094/32b8e275-d481-40c1-94bc-20687db10155)
