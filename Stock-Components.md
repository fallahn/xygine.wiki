xygine includes a few useful stock components by default. These are:

######AnimatedDrawable
This allows animated sprites to be attached to an entity. Full control is provided via access to frame size, count, rate properties, and a utility class Animation provides management for ranges of different lengths / sizes inside a single sprite sheet. `AnimatedDrawable` also parses animation data stored in json formatted files, a simple editor for which, written in .net, is [available as part of the xygine repository](https://github.com/fallahn/xygine/tree/master/SpriteEditor).

######AnimationController
Control of animation triggers based on events is provided through a component which sits in the scene responding to custom messages and despatching [commands](https://github.com/fallahn/xygine/wiki/Commands) to other nodes to play specific animations.

######ParticleController
Similar to the `AnimationController` the `ParticleController` component is designed to sit in the scene graph attached to an entity, responding to events in the scene and despatching [commands](https://github.com/fallahn/xygine/wiki/Commands) to other entities, firing their particle systems.

######ParticleSystem
A highly flexible particle system which can be attached to any entity for effects such as explosions or trails. Particle systems can be controlled manually, or via events and commands despatched from the `ParticleController` component.

######QuadTreeComponent
Any entities with a `QuadTreeComponent` are added to the scene's quad tree for spatial partitioning, useful for collision queries and render culling. All components attached to an entity with a `QuadTreeComponent` require their `localBounds()` and `globalBounds()` functions to be defined, so that the global bounds of the entity can be properly calculated.

######SfDrawableComponent
A templated drawable component which allows easy wrapping of SFML drawables such as text, shapes or sprites. For example to attach a text object to an entity:

    auto textComponent = std::make_unique<xy::SfDrawableComponent<sf::Text>>(messageBus);
    auto& text = textComponent->getDrawable();
    text.setFont(font);
    text.setString("hello!");
    entity->addComponent<xy::SfDrawableComponent<sf::Text>>(textComponent);