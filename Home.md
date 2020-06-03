# Grid-Particles
## Install
Install GridParticles.py just like other add-ons. Do not install render.py
## Documentation:
### Voxelgrid Main:
1. **emitter:**
Here you need to select the object that has particle system. If object is not selected or non-mesh object is selected then New Voxelgrid operator does not activate.
2. **New Voxelgrid:**
This operator will create new Voxelgrid object.Once created you can access it's properties in Voxelgrid Properties Panel. This object is responsible for manipulating the particles.
3. **Del Voxelgrid:**
This operator will delete voxelgrid object and particle system will not be affected anymore.

### Voxelgrid Properties:
1. **Dimension:**
This property will control the dimension of voxelgrid object. In which area particles will be affected is controlled by this property. You can turn on Visulization to visualize in your 3d view. 
2. **Resolution:**
This property define the resolution of the voxelgrid object. Use Visulization to visualize in your 3d view. 
3. **Seed:**
To reflect the change you need to create new voxelgrid object. Takes effect when creating new voxelgrid object.Does not work in real-time
4. **Visualization:**
This property will draw on your 3d-View to help visualize the voxelgrid-object.
5. **Color:**
Color of visualization in 3d-view.

## How to Render:
To render still image, it is the regular rendering process.
To  render animation, open render.py in text editor of blender and run script. Before hitting run script, set your file format to any image file format. If it's movie format then it will not work. Script will create a folder named "Render" in your blend file directory. While executing blender might freeze but don't worry it is rendering your animation.

## How it works:
Voxelgrid object is 3 dimensional object consisting of voxels.
Each voxel has a direction vector, which could be in [positive-X,negative-X,positive-Y,negative-Y,positive-Z,negative-Z].
If particle is in a voxel then it will be affected by that voxel's direction vector.