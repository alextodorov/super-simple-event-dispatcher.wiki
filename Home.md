Welcome to the ### Super Simple Event Dispatcher wiki!

## How to use it:

   Create a new instance of the provider:

   `$provider = new EventProvider();`

    Than register listeners:

    `$provider->addListener($listener, $eventName, $priority);`
    
   Listeners could be any callable (function, object etc.)

   Than create a dispatcher and pass the provider as an argument:

    `$dispatcher = new EventDispatcher($provider);`

    You can dispatch an event:

    `$dispatcher->dispatch($event);`

    The $event should implement StoppableEventInterface.

    