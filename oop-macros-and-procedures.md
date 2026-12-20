# OOP Macros And Procedures

### Object

The reserved word _Object_ is used to define objects that conform the **ObjAsm** model. An object is a structure that contains a fixed number of members. Each member is either a variable, which contains data of a particular type, or a method, which performs an operation on these data.

An object can inherit members from another object. The inheriting object is a descendant and the object inherited from, is an ancestor.

### ObjectEnd

The reserved word _ObjectEnd_ is used to terminate the object definition started with Object.

### VirtualMethod

The reserved word _VirtualMethod_ is used to define a method whose entry point is resolved at run-time (late binding), using the address stored in the object Virtual Method Table (VMT). A static method cannot be redefined at run-time at an object's instance level.

### VirtualAbstract

The reserved word _VirtualAbstract_ is used to define a static method whose implementation is not defined in the object declaration in which it appears; its definition is instead deferred to descendant objects.  An abstract method defines only placeholder for an execution address in the VMT, but not the underlying method code.

Overriding an abstract method is identical to override a normal virtual or dynamic method, except that in the implementation of the method, an inherited method is not available to be called (see _ACall_).

Calling an abstract method through an object that has not overridden the method will generate an exception at run time, since the execution address is set to FFFFFFFFh. You can provide your own address to handle such situations, i.e. displaying an error message.

### DynamicMethod

The reserved word _DynamicMethod_ is used to define a method whose entry point is resolved at run-time using the address stored in the object's instance. This makes possible to redefine this address at run-time for each instance.

### DynamicAbstract

Same as _VirtualAbstract_, but applied to a dynamic method.

### InterfaceMethod

The reserved word _InterfaceMethod_ is used to define a special method to invoke COM compliant methods.

### RedefineMethod

The reserved word _RedefineMethod_ is used to redefine a method into an object declaration. The inherited code is replaced with the new declared procedure.

### StaticMethod

The reserved word _StaticMethod_ is used to define a method whose entry point is resolved at compile-time. The concept of bound methods is equivalent to "early binding" in other languages. The advantage of these methods is that the execution time is slightly shorter.

### InlineMethod

The reserved word _InlineMethod_ is used to define a method that works like a macro. An inline method acts like a macro. It expands where the call is made. Like static methods, no polymorphism can be applied. The method definition must be done similar to a macro.

### ObsoleteMethod

The reserved word _ObsoleteMethod_ is used to strip a method from an object declaration.

### DefineVariable

The reserved word _DefineVariable_ is used to reserve data storage for an object member of any type. This variable can be initialized at compile time to reduce the constructor code size and execution time.

### Embed

The reserved word _Embed_ is used to reserve data storage for an object inside another object like another variable defined with _DefineVariable_. The embedded object members are automatically initialized at compile time.

### Event

The reserved word _Event_ is used with Windows applications to trigger some method, when a corresponding message is sent to the WndProc procedure.

A shorter way to define an Event and a corresponding method is using the _VirtualEvent_ or _DynamicEvent_ for a _VirtualMethod_ or a _DynamicMethod_ respectively.

### Override

The reserved word _Override_ is used to redefine a static or dynamic method at run-time.

Redefining a static method will affect all instances of the object, while redefining a dynamic method only affects a specific object instance.

### ($)ICall

The reserved word _ICall_ is used to call an interface method following the rule of COM method invocation.

### ($)OCall

The reserved word _OCall_ is the normal way to call a method. If it is a static or private method, the execution address is taken from the object template, while if it is a dynamic method, the execution address is taken from the object instance data.

### ($)TCall

The reserved word _TCall_ is used to call a method using always the execution address stored in the object template, regardless of the value stored in the object instance data.

### ($)ACall

The reserved word _ACall_ is used to call an ancestor method using the execution address stored in the ancestors object template.

### ($)DCall

The reserved word _DCall_ is used to call a method, linking it directly at compile-time. No object member is used to call the procedure.

### ($)MethodAddr

The reserved word _MethodAddr_ is used to obtain the execution address of a method.

### ($)New

The reserved word _New_ is used to create an instance of an object. A constructor can be supplied to be executed immediately after the instantiation.

### Destroy

The reserved word _Destroy_ is used to safely free an allocated object instance. Before the memory is released, the destructor _Done_ is called.

### Kill

The reserved word _Kill_ is used to free an allocated object instance. No validation check is performed. Before the memory is released, the destructor _Done_ is called.

### SetObject

The reserved word _SetObject_ is used to assign an object type to a register.

### ReleaseObject

The reserved word _ReleaseObject_ is used to release a previous assignment done with _SetObject_.

### GetObjectID

This is a procedure to retrieve the object's ID, specified with the _Object_ macro.

### SysInit

This is a macro that must be placed at the beginning of every application. It is the runtime initialization of the OOP model. First, it loads the _hInstance_ and _hProcessHeap_ variables and starts the object chain setting the _pFirstObject_ pointer.

Finally, it invokes all defined _Startup_ methods. When this special BoundMethod is called, it passes a pointer to the object template as instance pointer (_pSelf_). That allows performing some special initialization on the template or some registration work to the OS.

### SysDone

This macro is the counterpart of _SysInit_ and must be placed at the end of every application. It invokes the declared Shutdown methods of all objects in the reverse order of the Startup methods. The instance pointer (_pSelf_) points again to the object template. This allows the application to perform some work on resources or some unregistration work to the OS.

### &#x20;SysSetup

This macro is required to setup the OOP model and is called right after _Model.inc_ is included. Its arguments, in any order, select the support level and target (OOP, WIN32/WIN64, CON32/CON64, NUI32/NUI64, LIB32/LIB64, DLL32/DLL64, UEFI32/UEFI64), the string type (ANSI\_STRING or WIDE\_STRING), the target processor with CPU(...), the debugging subsystem with DEBUG(...) and its options, an output file SUFFIX and a quoted source identification. See [System setup](using-the-model.md#system-setup).

### Method

The reserved word _Method_ is used to indicate that the following lines of code are part of an object method. It also sets the scope, necessary for other macros. The syntax is similar to the _proc_ syntax.

### MethodEnd

The reserved word _MethodEnd_ is used to indicate the end of a method. It finalizes all assumptions on registers which were done with previous _SetObject_ macros, sets the End Of Method (_@@EOM_) label and executes a _ret_ instruction. An optional parameter can modify the ret instruction.
