Welcome to the MtconnectTranspiler wiki!
======

# What is *MTConnect*?
*MTConnect* refers to the *MTConnect standard (ANSI/MTC1.4-2018)*, which:

> ... offers a semantic vocabulary for manufacturing equipment to provide structured, contextualized data with no proprietary format.
-[mtconnect.org](https://www.mtconnect.org/)

# What is `MtconnectTranspiler`?
The `MtconnectTranspiler` library is intended to provide a framework for deserializing the SysML model for MTConnect&reg; and passing that model along to be transpiled into another format.

For example, the core of the `MtconnectTranspiler` is capable of deserializing the SysML model (XMI) into a object-oriented model that is contextual to the MTConnect standard. This contextual model can then be used to automatically generate C# files representing `Enum`s, `class`es, and more. This is used in other projects like the `MtconnectCore` library which uses these `Enum`s and `class`es to perform validation on MTConnect&reg; implementations.