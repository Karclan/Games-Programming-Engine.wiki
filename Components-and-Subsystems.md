A subsystem is a class that handles the functionality of various components. When a component is added to a game object, the object manager will also send a shared pointer to it to any subsystem that handles it. For example, the RenderSystem class handles all components to do with rendering (renderers, cameras, lights etc). It will store references to these components in various data structures and call required functions in them each frame.

When a new component or subsystem is created it needs to be integrated into the engine properly. This page of the wiki explains how, using the Physics system as an example.



###Creating a new subsystem

Creating a new subsystem is easy. Create the class as normal. Then make an instance of the class in the Engine class as a member variable (usually on the stack unless there is a good reason to use dynamic memory, which there probably isn't!). In the case of the physics system, I just added this to the engine.h:

    PhysicsSystem _physicsSys;

The object manager class is going to need a reference to this as well as it will be the one that adds new components to it when new game objects are created. E.g. create a variable of type pointer to PhysicsSystem in the ObjectManager class

    PhysicsSystem* _physicsSys;

Then hook it up through the startUp function

    ObjectManager* ObjectManager::startUp(RenderSystem &rendSys, PhysicsSystem &physicsSys)
    {
        ObjectManager* inst = ObjectManager::get();
        inst->_rendSys = &rendSys;
        inst->_physicsSys = &physicsSys;
        return inst;
    }

Then note in the startup function in the Engine class, where it calls ObjectManager::startUp

    _objMngr = ObjectManager::startUp(_rendSys, _physicsSys);

Now it's all linked up! You just need to call the appropriate functions in the new subsystem from the main game loop in the engine class. For example, all physics will be done with a fixed time step. So I want a fixedUpdate function in the PhysicsSystem class that is called by the engine every fixed time step (look at the Engine::update() function, each part of the game loop is commented to show what it does!).



###Creating a new component