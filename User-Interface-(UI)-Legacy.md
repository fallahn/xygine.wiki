### This is legacy documentation
Current Wiki index can be found [here](https://github.com/fallahn/xygine/wiki/Home)


xygine provides two types of user interface, both of which are designed to be easily extended by user applications. For rapid prototyping and debugging xygine allows creation of immediate mode UIs using the popular [ImGui](https://github.com/ocornut/imgui) library. It also has a set of classes designed for in-game menus based upon a callback system, which can be found in the `UI` namespace.

#### Immediate mode user interfaces
Immediate mode windows are useful when debugging and prototyping applications as they are able to work directly with variables in the application at run-time. ImGui (also aliased as `nim`) windows are ubiquitous in xygine, particularly in debug mode, and can be seen at work when opening the console with F1 for example. To add your own window simply register a function used to draw it with the current `xy::App` instance:

    xy::App::addUserWindow(
        [this]()
        {
             nim::Begin("MyWindow");
             //draw a control
             nim::End();
        }, this);

Code for drawing a window and its controls is identical to the usage of ImGui, documentation for which can be found [here](https://github.com/ocornut/imgui/blob/master/imgui_demo.cpp).  
  The second parameter of `addUserWindow()` is optional, but also important. This allows xygine to identify the object which registered the user window, as attempting to draw the window after the parent object has been destroyed will cause an error. If you wish to register a window with a limited lifetime (for example within a single state) the object's `this` pointer can be passed as a second parameter when adding the window. Then in the object's destructor you call

    xy::App::removeUserWindows(this);

The xygine application will then remove *all* windows currently registered via the `this` pointer, making sure everything is properly tidied up.

    MyObject::MyObject()
    {
        xy::App::addUserWindow(
            [this]()
            {
                nim::Begin("My Debug Window");
                nim::SliderFloat("Gravity", &m_gravity, 0.f, 10.f);
                nim::End();
            }, this);

        xy::App::addUserWindow(
            []()
            {
                nim::Begin("A Button");
                if(nim::Button("Click Me")) xy::Logger::log("Flunge", xy::Logger::Type::Info);
                nim::End();
            }, this);

        xy::App::addUserWindow(
            []()
            {
                nim::Begin("Another Window");
                nim::Text("Red lorry, yellow lorry");
                nim::End();
            }, this);
    }

    MyObject::~MyObject()
    {
        xy::App::removeUserWindows(this);
    }

The `imgui/CommonDialogs` header contains functions for creating oft-used windows such as a file browse dialogue, or a message window. While `nim` windows are useful for this kind of work they can be slightly more demanding on drawing, and are also not easily customisable with sfml sprites, graphics or textures. For example building a main menu for your game would likely be more suited to more tradition callback style user interfaces.

#### Traditional mode user interfaces
xygine's `UI` namespace contains a series of classes used for creating menus and user interfaces based around a callback design. All classes are derived from `xy::UI::Control`, allowing custom controls to easily be created and integrated with the existing UI classes. To create a UI layout first a container object must be created, usually as a member of the class to which is belongs, for example the [MenuMainState](https://github.com/fallahn/xygine/blob/legacy/Example/include/MenuMainState.hpp) class found in the example application. Container objects should handle any events via `handleEvent()` which also takes a parameter containing the current mouse position, as this is used when updating the UI controls with user input. `Container::update()` can also be optionally called once per frame, which in turn calls `update()` on each child control. This may be necessary if a control requires time-based animation updates for example. Controls should be added to a container via the templated factory function:

    auto button = xy::UI::create<xy::UI::Button>(font, buttonTexture);
    button->setText("Click Me!");
    m_container.addControl(button);
    button->addCallback(
        []()
        {
            xy::Logger::log("Button was pushed!", xy::Logger::Type::Info);
        });

Note that the `create<T>()` function returns a `std::shared_ptr<T>` so the control handle is still valid after it has been added to the container, and its properties may continue to be modified. xygine includes a basic range of controls such as buttons, checkboxes, sliders and text input boxes - but custom controls can easily be created by implementing the interface found in `xy::UI::Control`. The container class is a drawable (and transformable), so drawing this as any other sfml drawable will draw it, and all of its child controls to the given render target. It may also be worth noting that this means these kinds of UIs maybe be attached to entities within a scene graph, via the `SfDrawableComponent` class, which is not possible with immediate mode windows.