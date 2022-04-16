# Guidelines

### Measurements

- 1 tile in OpenRCT2 is 4 by 4 Blender units in size. 
- [1 OpenRCT2 height unit](https://github.com/OpenRCT2/OpenRCT2/wiki/Sizes-and-angles-in-the-game-world) is ~1.63299 in Blender Units.

### Materials

- Any texture should have Interpolation enabled with either the FELINE or Area filter for more detail.
- Disable mipmapping on textures for crisper textures.
- Set the diffuse intensity to 1
- Set the specularity shader to "Phong"
- Use the "Recolorable" 1-3 for recolorable sections, or set the material pass index on your custom material to 1, 2 or 3

### Anti-Aliasing

- Consider [this research](https://github.com/OpenRCT2/OpenGraphics/wiki/Anti-Aliasing) to decide on the best settings.
