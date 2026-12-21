# Sprite Humanoid V2 (32 DoF)

The `V2_32DoF` branch contains the December 11, 2026 FreeCAD design for
Sprite V2, a humanoid robot with 32 degrees of freedom. V2 adds a dedicated
waist assembly. The redesigned chest houses two 4 Ah batteries and includes
mounts for the electronics.

<p align="center">
  <img src="sprite_photo.png" width="420" alt="Sprite V2 with exposed chest frame, waist linkages, pelvis, right arm and right leg">
  <br>
  <em>The chest, waist and front pelvis covers are hidden. The robot’s right arm and leg (left in the image) show the motors and linkages.</em>
</p>

## Open the assembly

1. [Download the V2_32DoF ZIP](https://github.com/TonyInvent/sprite_humanoid_freecad/archive/refs/heads/V2_32DoF.zip)
   and extract it, or clone the branch with the command below.
2. Keep all `.FCStd` files together. The assembly uses relative links to
   load its parts and subassemblies.
3. Open [`00-SPRITE.FCStd`](00-SPRITE.FCStd) in FreeCAD 1.1. Use **Fit all**
   to bring the full robot into view.

```sh
git clone --branch V2_32DoF --single-branch https://github.com/TonyInvent/sprite_humanoid_freecad.git
```

## Explore the design

| Subsystem | FreeCAD files |
| --- | --- |
| Waist mechanism | [`01-WAIST.FCStd`](01-WAIST.FCStd), [`02-WAIST-UP.FCStd`](02-WAIST-UP.FCStd), [`03-WAIST-LINK.FCStd`](03-WAIST-LINK.FCStd) |
| Pelvis and legs | [`01-PELVIS.FCStd`](01-PELVIS.FCStd), [`02-LEG-LEFT.FCStd`](02-LEG-LEFT.FCStd), [`02-LEG-RIGHT.FCStd`](02-LEG-RIGHT.FCStd) |
| Upper body | [`01-UPPER.FCStd`](01-UPPER.FCStd), [`02-CHEST.FCStd`](02-CHEST.FCStd), [`02-HEAD.FCStd`](02-HEAD.FCStd) |
| Arms | [`02-ARM-LEFT.FCStd`](02-ARM-LEFT.FCStd), [`02-ARM-RIGHT.FCStd`](02-ARM-RIGHT.FCStd) |

## License Notice

Copyright (C) 2026 BeijingDynamics.

These hardware design source files are licensed under the CERN Open Hardware
Licence Version 2 - Strongly Reciprocal (`CERN-OHL-S-2.0`). See
[`LICENSE`](LICENSE) for the full license text.

[Original source location](https://github.com/BeijingDynamics/sprite_humanoid_freecad)

The design files and any products made from them are provided without warranty.
Verify dimensions, materials, fasteners, loads, clearances, manufacturing
tolerances, motor ratings, wiring, safety limits, and assembly procedures
before fabrication or use.
