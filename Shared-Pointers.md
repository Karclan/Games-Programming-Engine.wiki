Smart pointers can be used to create pointers with automated memory management (garbage collection etc). They sacrifice a bit of performance in exchange for being safer. Shared pointers are one form of smart pointer. They share ownership of the memory, meaning that the object created on the heap will remain there until all shared pointers to it go out of scope. It will then be automatically deleted. By passing components around as shared pointers, we can send them to different subsystems (rendering, physics etc) without worrying about clearing up the memory afterwards.

To create a shared pointer:

    std::shared_ptr<Component> myPointer;

This creates a shared pointer to a component with the default constructor, meaning it is set to null. You can check to see if a shared pointer is pointing to null with any of the following

    myPointer == nullptr;   // compare to nullptr
    myPointer == NULL;      // compare to NULL
    !myPointer;             // simply use as a bool. False == null