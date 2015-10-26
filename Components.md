Components
----------

Components are used to define the behaviour of entities. Entities can  
have multiple components attached to them, allowing a flexible method  
of creating new behaviours or graphics. xygine includes a few stock  
components, but the real power of an ECS system is expressed through  
creating custom components.

#####Custom Components

Custom components can easily be created by inheriting from xy::Component  
and implementing its pure virtual functions. Two functions of note are  

    type() const
    
and

    uniqueType() const
    
which return IDs used internally by xygine. type() must return either  
xy::Component::Type::drawable or xy::Component::Type::script (or possibly  
xy::Component::Type::physics, although this is not implemented by default)  
to indicate the general use of the component. Returning a drawable type  
allows xygine to add the component to the rendering list, whereas  
script type components are used to define some kind of logic or behviour.  
Unique type IDs are used when accessing components attached to an entity.  
Custom components require a unique ID (defined internally as sf::Int32)  
which can be defined via an enum. xygine contains a few default components  
whose IDs are found in xy::Component::UniqueId. To extend these the  
recommended method is to create a new enum, where the first value is that  
of xy::Component::UniqueId::Count. This ensures custom IDs are not only  
unique, but will remain so should more default components be added to  
xygine in the future.

    enum MyComponentID
    {
        TriangleComponent = xy::Component::UniqueId::Count,
        LogicComponent,
        AIComponent //etc...
    }

