User interface (or UI) elements in xygine can be created in one of two ways, depending on their intended usage. Immediate mode UIs are created via Dear ImGui which is embedded in xygine and exported via the `xy::Nim` namespace. Callback UIs are created via the ECS and are ideal for in-game menu systems which interect with the rest of the Scene.

##### Immediate Mode UIs
Immediate mode UIs are are very useful for creating interfaces which works on 'live' data, such as debug output, or creating development tools where the user interface updates object properties, such as the values of shader uniforms. There is an example of this kind of usage in the `SimpleParticleEditor` project in the xygine repository.

To use the immediate mode UI in xygine include <xyginext/gui/GuiClient.hpp> and <xyginext/gui/Gui.hpp>. The UI can either draw a stand alone window, or create a new tab which appears in the console window, opened by pressing F1. In either case the class which declares the UI must inherit `GuiClient`. As immediate mode UIs tend to work on live data, then their lifetime has to be correctly managed so that it matches the lifetime of the data with which they work. To do this use either

    registerConsoleTab("Some Tab", myTabFunction);

or

    regiterWindow(myWindowFunction);

Both of these are supplied by the `GuiClient` interface, and make sure that any class that uses them will also automatically remove any registered UI elements. The functions `myTabFunction` and `myWindowFunction` supplied as arguements contain the code required to draw either of the UI elements, and work in exactly the same way as Dear ImGui. The only difference is that, due to the way ImGui functions are exported from the library, UI functions exist in the `xy::Nim` namespace.

    auto myTabFunction = []()
    {
        xy::Nim::text("Hello World!");
    };

    auto myWindowFunction = []()
    {
        xy::Nim::begin();
        xy::Nim::slider("My Slider", output, 1.f, 100.f);

        if(xy::Nim::button("Click Me!"))
        {
            std::cout << "button clicked!\n";
        }

        xy::Nim::end();
    }

Note that the window function requires `begin()` and `end()` - but the tab function does not!

##### Callback Based UIs
Game menus are usually more suited to callback UIs. These are created via a `Scene` using the ECS. To create a button from a `Sprite` entity all that is needed is to add a `UIHitBox` component, and add a `UISystem` to the active Scene. The UIHitbox component provides an active 'area' within which mouse events are received, and an array of callback IDs that refer to the callback to be performed on specific events. Such callbacks are registered via the `UISystem` and can be applied to one or more `UIHitBox` components.

    std::uint32_t clickOne = scene.getSystem<xy::UISystem>().addMouseButtonCallback(
        [](xy::Entity e, sf::Uint64 flags)
        {
            if(flags & xy::UISystem::LeftMouse)
            {
                std::cout << "Click One!\n";
            }
        });

    std::uint32_t clickTwo = scene.getSystem<xy::UISystem>().addMouseButtonCallback(
        [](xy::Entity e, sf::Uint64 flags)
        {
            if(flags & xy::UISystem::LeftMouse)
            {
                std::cout << "Click Two!\n";
            }
        });

    std::uint32_t mouseEnter = scene.getSystem<xy::UISystem>().addMouseMoveCallback(
        [](xy::Entity e, sf::Vector2f delta)
        {
            e.getComponent<xy::Sprite>().setColour(sf::Color::Red);
        });

    std::uint32_t mouseExit = scene.getSystem<xy::UISystem>().addMouseMoveCallback(
        [](xy::Entity e, sf::Vector2f delta)
        {
            e.getComponent<xy::Sprite>().setColour(sf::Color::White);
        });

    auto entity = scene.createEntity();
    entity.addComponent<xy::Transform>().setPosition(positionOne);
    entity.addComponent<xy::Drawable>();
    auto bounds = entity.addComponent<xy::Sprite>(spriteTexture).getTextureBounds();
    entity.addComponent<xy::UIHitBox>().area = bounds;
    entity.getComponent<xy::UIHitBox>().callbacks[xy::UIHitBox::MouseUp] = clickOne;
    entity.getComponent<xy::UIHitBox>().callbacks[xy::UIHitBox::MouseEnter] = mouseEnter;
    entity.getComponent<xy::UIHitBox>().callbacks[xy::UIHitBox::MouseExit] = mouseExit;

    entity = scene.createEntity();
    entity.addComponent<xy::Transform>().setPosition(positionTwo);
    entity.addComponent<xy::Drawable>();
    bounds = entity.addComponent<xy::Sprite>(spriteTexture).getTextureBounds();
    entity.addComponent<xy::UIHitBox>().area = bounds;
    entity.getComponent<xy::UIHitBox>().callbacks[xy::UIHitBox::MouseDown] = clickTwo;
    entity.getComponent<xy::UIHitBox>().callbacks[xy::UIHitBox::MouseEnter] = mouseEnter;
    entity.getComponent<xy::UIHitBox>().callbacks[xy::UIHitBox::MouseExit] = mouseExit;

In the above example the bounds of the sprite is used to define the `UIHitBox` area. Notice that the two buttons have different mouse click callbacks assigned - but also both share the same enter/exit callbacks used highlight the currently hovered button.

As the system also requires access to the current input event it should be forwarded via

    scene.getSystem<xy::UISystem>().handleEvent(evt);

For a full list of available callbacks for mouse, keyboard and joystick events, see the [doxygen documentation](https://fallahn.github.io/xyDocs/).