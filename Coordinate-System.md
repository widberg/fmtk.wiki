There are both 3D and 2D coordinate systems used in FUEL for different purposes. These systems differ from the ones used by popular tools and libraries so care must be taken to convert between the systems.

# 3D

3D coordinate systems are used to represent translations, rotations, and scales in 3-dimensional space. This is most useful for storing information about nodes, meshes, and animations among other things.

## Relevant Coordinate Systems

There are several coordinate systems that are necessary to be aware of when modding FUEL.

### FUEL Coordinate System

+X goes right, +Y goes up, and +Z comes out of the screen. Right-handed.

### Direct3D 9 Coordinate System

[Direct3D 9 Coordinate Systems](https://learn.microsoft.com/en-us/windows/win32/direct3d9/coordinate-systems)

+X goes right, +Y goes up, and +Z goes into the screen. Left-handed.

### Blender Coordinate System

[Blender coordinate system](https://docs.blender.org/manual/en/2.79/editors/3dview/navigate/align.html#axes)

+X goes right, +Y goes into the screen, and +Z goes up. Right-handed.

## Conversions

### Blender to FUEL

To convert from Blender's coordinate system to FUEL's coordinate system one must rotate the mesh +90 degrees around the X-axis such that +Y after the rotation points in the direction of +Z before the rotation and +Z after the rotation points in the direction of -Y before the rotation. It is important to note that the Z component does not need to be negated after this rotation since in FUEL's coordinate system +Z points out of the screen instead of into it. Furthermore, it is not sufficient to simply swap the Y and Z components since this will convert the coordinate system from right-handed to left-handed and meshes will appear mirrored.

The simplest solution to the difference between Blender's Z-up world and FUEL's Y-up world is to create your meshes sideways in Blender as if Y were up. If you intend to convert between these coordinate systems in an Import/Export script you must take care to do the conversion in all places. These include but are not limited to vertex positions, normals, tangents, quaternions, and transformation matrices.

### FUEL to Direct3D 9

To convert from FUEL's coordinate system to Direct39 9's coordinate system one must negate the Z component since +Z goes into the screen in Direct3D 9's coordinate system and out of the screen in FUEL's. The game handles this conversion automatically using the view matrix.

# 2D

2D coordinate systems are used to represent UV coordinates.

## Relevant Coordinate Systems

### FUEL/Direct 3D 9 Coordinate System

FUEL and Direct3D 9 share the same texture coordinate system.

[Direct3D 9 Texture Coordinate System](https://learn.microsoft.com/en-us/windows/win32/direct3d9/texture-coordinates)

(0, 0) top left, (1, 1) bottom right.

### Blender Coordinate System

[Blender Texture Coordinate System](https://blender.stackexchange.com/a/23174/67478)

(0, 0) bottom left, (1, 1) top right.

## Conversions

### Blender to FUEL/Direct 3D 9

Since the coordinate systems are flipped about the x-axis relative to each other, they can be easily converted back and forth by subtracting the y component from 1 while keeping the x component fixed `(x, 1 - y)`.
