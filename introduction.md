# Introduction



**ObjAsm** is a **MASM®‑compatible, single‑inheritance, object‑oriented implementation** for x86 and x64 hardware. It allows you to perform complex tasks and develop large projects efficiently, while still leveraging the power and speed of assembly language. ObjAsm comes with an extensive, optimized, and thoroughly tested object repository and procedure library that can be immediately integrated into your applications.

**Object-Oriented Programming (OOP)** is a programming paradigm widely used in high-level languages such as C++, Pascal, and Python. Its primary goal is to **encapsulate data and the code that operates on that data within a single entity, called an object**. The data and associated code are collectively known as **object members**. Key aspects of OOP include:

* **Methods:** The code within an object usually operates on its own data and consists of procedures called methods.
* **Encapsulation:** The data inside an object is considered private, and only the object’s own code should access it directly. While assembly allows you to bypass this rule, doing so is at your own risk. Object data can include any type, even other objects.
* **Instantiation:** To use an object, you must first create it in memory. This process is called **instantiation**, and the resulting object is referred to as an **instance**. You can create multiple instances, each maintaining its own state, and destroy them when they are no longer needed to free memory.
* **Inheritance:** You can design new objects based on existing ones through **inheritance**, enabling the reuse of proven code. By extending or modifying object members, you can build complex applications efficiently.

At its core, **ObjAsm** provides a collection of **macros and procedures** that implement the object-oriented model in assembly with **negligible overhead**, combining the low-level control of assembly with the structured approach of OOP.
