There are both 3D and 2D coordinate systems used in FUEL for different purposes. These systems differ from the ones used by popular tools and libraries so care must be taken to convert between the systems. Additional considerations must be made when making an importer/exporter for FUEL's object formats based on this information.

# 3D

3D coordinate systems are used to represent translations, rotations, and scales in 3-dimensional space. This is most useful for storing information about nodes, meshes, and animations among other things.

## Relevant Coordinate Systems

There are several coordinate systems that are necessary to be aware of when modding FUEL.

### FUEL Coordinate System

`+X` goes right, `+Y` goes up, and `+Z` comes out of the screen. Right-handed. Clockwise.

### Direct3D 9 Coordinate System

[Direct3D 9 Coordinate Systems](https://learn.microsoft.com/en-us/windows/win32/direct3d9/coordinate-systems)

`+X` goes right, `+Y` goes up, and `+Z` goes into the screen. Left-handed. Clockwise.

### Blender Coordinate System

[Blender coordinate system](https://docs.blender.org/manual/en/2.79/editors/3dview/navigate/align.html#axes)

`+X` goes right, `+Y` goes into the screen, and `+Z` goes up. Right-handed. Counter-clockwise.

## Winding Order

A concept closely related to 3D coordinate systems in meshes is the idea of a ["winding order."](https://cmichel.io/understanding-front-faces-winding-order-and-normals) The winding order of a system defines which side of a face is considered the front. This information can be used to perform ["back-face culling,"](https://en.wikipedia.org/wiki/Back-face_culling) an optimization in which faces that are not facing the camera are not rendered. Furthermore, when converting from a right-handed to a left-handed system, or in the opposite direction, the winding order must be reversed too if the handedness conversion is done by some transformation other than [negating the `z` component](https://stackoverflow.com/questions/24095804/reverse-vertex-winding-order-using-matrices#comment37173146_24096080); although, no winding order is tied to a particular handedness.

## Conversions

### Blender to FUEL

To convert from Blender's coordinate system to FUEL's coordinate system one must rotate the mesh `-90` degrees about the X-axis such that `+Y` after the rotation points in the direction of `+Z` before the rotation and `+Z` after the rotation points in the direction of `-Y` before the rotation. It is important to note that the Z component does not need to be negated after this rotation since in FUEL's coordinate system `+Z` points out of the screen instead of into it. Furthermore, it is not sufficient to simply swap the Y and Z components since this will convert the coordinate system from right-handed to left-handed and meshes will appear mirrored about the `yz`-plane, this solution would, however, counteract the difference in winding order between Blender and FUEL, requiring no change to index order. Since the winding order is reversed between Blender and FUEL, the order of indices per face must be reversed when converting between these systems without also converting the handedness.

The simplest solution to the difference between Blender's Z-up world and FUEL's Y-up world is to create your meshes sideways in Blender as if Y were up. If you intend to convert between these coordinate systems in an import/export script you must take care to do the conversion in all places. These include but are not limited to vertex positions, normals, tangents, quaternions, and transformation matrices.

A more complete solution would be to rotate the mesh -90 degrees about the X-axis before exporting such that when FUEL loads the mesh and applies the +90 degree rotation it is as if the mesh is as it appeared in Blender.

For some reason, the `x` and `z` components of normals and tangents need to be swapped when importing/exporting. Also, there is a `w` component to tangents and normals that appears to be unused in mesh shaders but other shaders use this component to represent a `[-1, 1]` scale to be applied to the other 3 components, `handedness`, or `occlusion` as the variables are named in the shader.

Also, Blender allows transformations to meshes that are not applied to the mesh vertices directly. These transformations must be taken into account when exporting and applied to the exported vertices, otherwise, the mesh will not appear the same in FUEL as it does in Blender. Additionally, vertex positions, normals, and tangents [do not receive the same transformation](https://math.stackexchange.com/a/767553/372680). This can be done manually before exporting by using the [Apply menu](https://blender.stackexchange.com/a/3648/67478) to apply the transformation directly to the mesh vertices.

### FUEL to Direct3D 9

To convert from FUEL's coordinate system to Direct39 9's coordinate system one must negate the Z component since `+Z` goes into the screen in Direct3D 9's coordinate system and out of the screen in FUEL's. The game handles this conversion automatically using the projection matrix. Although this changes the handedness, no conversion is necessary for the index order [since negating the `z` component doesn't affect the winding order in Direct3D 9](https://gamedev.stackexchange.com/a/24478/52594).

## Additional Information

Internally 3D points are stored with the components in the following order.

```cpp
struct Vec3f
{
    float x;
    float y;
    float z;
};
```

Rather confusingly, some in-game development menus will swap the names of the `y` and `z` components when displaying the player's location portraying the illusion that FUEL is a Z-up world.

# 2D

2D coordinate systems are used to represent UV/texture coordinates in various tools and libraries.

## Relevant Coordinate Systems

### FUEL/Direct 3D 9 Coordinate System

FUEL and Direct3D 9 share the same texture coordinate system.

[Direct3D 9 Texture Coordinate System](https://learn.microsoft.com/en-us/windows/win32/direct3d9/texture-coordinates)

(0, 0) top left, (1, 1) bottom right, and (.5, .5) at the center.

```plaintext
(0, 0)-----(1, 0)
   |          |
   | (.5, .5) |
   |          |
(0, 1)-----(1, 1)
```

### Blender Coordinate System

[Blender Texture Coordinate System](https://blender.stackexchange.com/a/23174/67478)

(0, 0) bottom left, (1, 1) top right, and (.5, .5) at the center.

```plaintext
(0, 1)-----(1, 1)
   |          |
   | (.5, .5) |
   |          |
(0, 0)-----(1, 0)
```

## Conversions

### Blender to FUEL/Direct 3D 9

Since the coordinate systems are flipped about the `x`-axis relative to each other, they can be easily converted back and forth by subtracting the `y` component from `1` while keeping the `x` component fixed `(x, 1 - y)`.

# See Also

[Converting Between Coordinate Systems](https://www.geometrictools.com/Documentation/ConvertingBetweenCoordinateSystems.pdf)
