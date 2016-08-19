The `MeshRenderer` is responsible for drawing the model components in a scene. The `MeshRenderer` automatically translates the given scene's camera into 3D space and aligns it with the 2D world so that 3D models will fit, creating a 2.5D like effect. The mesh renderer itself is an SFML drawable, so can be drawn on top of a scene like any other drawable class, but can also return a drawable component, allowing the 3D view to be drawn on any layer in a `Scene`. The 3D rendering system is made up from a collection of classes which together allow the `MeshRenderer` to integrate with a `Scene`, after a small amount of setup.

####Models
Models are the 3D components which are attached to entities within the scene. They are comprised of Meshes and one or more Materials. The MeshRenderer is (as its name implies) in charge of the rendering of Models, unlike other drawable components, therefore valid model components can only be created via the MeshRenderer factory functions.

####Meshes


####Materials


#####Drawing 3D components