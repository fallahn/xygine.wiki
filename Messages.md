Entities, components, states, UI controls and any other class which has access  
to the messagebus can emit messages which are readable system-wide. Messages are  
designed to state events have happened, along with any pertinent data such as  
position or entity ID, rather than target any one specific object or system.  
Raising a message requires a data struct for message specific data, and a unique  
identifier to allow correct parsing of message data once a message is received.  
xygine contains a few built message types which is uses internally, an few preset  
IDs which can be found in xy::Message::Type. Because of this, when extending  
message types with new IDs, it is recommended that a new enum be created where the  
first member has the value of xy::Message::Count. For example:

    enum MyMessageId
    {
        SomeEvent = xy::Message::Count,
        AnotherEvent,
        ExampleEvent
    };

This ensures that not only are any new event IDs unique and won't clash with xygine's  
built in IDs, it will also gaurentee that you code will not break should more   
default IDs be added to xygine's built in message class.

To send a message over the message bus use the MessageBus::post() function, providing  
the data type of your message data as a template parameter, and the unique ID for that  
event. This function returns a pointer to the message data which can then be filled in.  

    auto msg = messageBus.post<MyEventData>(MyMessageId::SomeEvent);
    msg->myProperty = myValue;

IMPORTANT. MyEventData should be a trivial struct, with no more than a few POD type  
members. Trying to send a complicated object attached to a message is a sure fire way  
to induce trouble. If you want to broadcast more complicated data, then attach a  
pointer to that object to the message, not the object itself.

######Receiving messages