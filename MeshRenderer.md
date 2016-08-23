The `MeshRenderer` is responsible for drawing the model components in a scene. The `MeshRenderer` automatically translates the given scene's camera into 3D space and aligns it with the 2D world so that 3D models will fit, creating a 2.5D like effect. The mesh renderer itself is an SFML drawable, so can be drawn on top of a scene like any other drawable class, but can also return a drawable component, allowing the 3D view to be drawn on any layer in a `Scene`. The 3D rendering system is made up from a collection of classes which together allow the `MeshRenderer` to integrate with a `Scene`, after a small amount of setup.

####Models
Models are the 3D components which are attached to entities within the scene. They are comprised of Meshes and one or more Materials. The `MeshRenderer` is (as its name implies) in charge of the rendering of `Model` components, unlike other drawables, therefore valid `Model` components can only be created via the `MeshRenderer` factory functions.

####Meshes
The `Mesh` class stores the vertex data used by a model. A single `Mesh` can be shared between multiple `Model` components, and even have different materials assigned. As such `Mesh` objects should be resource managed, for which there is a [resource management](https://github.com/fallahn/xygine/wiki/Resource-Management) class. For convenience the `MeshRenderer` manages its own `MeshResource` instance, with which a `Mesh` can be registered along with a unique ID. Mesh data is created or loaded by `MeshBuilder` objects, of which xygine contains implementations for creating quads, cubes or loading [IQM](http://sauerbraten.org/iqm/) format model files. The `MeshBuilder` interface is designed to be inherited so that the user can implement their own loaders for specific mesh data types should they need. To load an IQM model for instance:

    xy::IQMBuilder ib("path/to/mesh.iqm");
    meshRenderer.load(Models::MyMeshID, ib);

this is only required once for each Mesh / ID combination, as the loaded model is now resource managed by the `MeshRenderer`. To create a `Model` component:

    auto modelComponent = meshRenderer.createModel(MyMeshID, messageBus);
    auto entity = xy::Entity::Create(messageBus);
    entity->addComponent(modelComponent)
    scene.addEntity(entity, xy::Scene::Layer::FrontMiddle);

Creating a `Model` component this way has the advantage of auto-assigning a default material, managed by the `MeshRenderer`, so that components can be used quickly and easily when drafting code.

####Materials
Materials define how a model is drawn. A single `Material` may be assigned to multiple models, and multiple materials may be assigned to one or more sub-meshes within a `Model`. Each Material makes use of single shader program, [resource managed](https://github.com/fallahn/xygine/wiki/Resource-Management) in the same way as all shaders in xygine, which defines how the material is drawn. xygine uses a deferred rendering system and contains a set of shaders designed specifically to work with it. While user shaders can be created they must match the uniform and attribute interface that xygine uses. xygine's shaders cover smooth, coloured, textured and bump mapped rendering, as well as vertex painted meshes. All the shaders also have a vertex skinned variant, used by animated models. These can be combined as necessary using sets of defines to declare which features are needed in a particular shader. To load a shader for a textured model with  bump mapping:

    m_shaderResource.preload(ShaderId::TexturedSkinned, DEFERRED_TEXTURED_BUMPED_SKINNED_VERTEX, DEFERRED_TEXTURED_BUMPED_FRAGMENT);

A full list of shader definitions is available in <xygine/mesh/shaders/DeferredRenderer.hpp>. Once a shader is loaded into the resource manager it is ready to be used with the `MaterialResource` class to create materials.

The `MaterialResource` class, as its name implies, is used to manage Material instances. Much like any other resource, materials are loaded in the resource manager, providing a unique ID and a shader to be used to render it. Materials can then be retrieved, properties modified, then applied to any models which require them.

To be continued...

#####Shadow Casting

####Drawing 3D components

#####Pre-transforming models
