Source: [MERange.sc]()

See also: [MENoteRange](https://github.com/iamsiriil/sc_musicengine/wiki/MENoteRange), [MENote](https://github.com/iamsiriil/sc_musicengine/wiki/MENote), [MERegister](https://github.com/iamsiriil/sc_musicengine/wiki/MERegister), [Range Symbols](https://github.com/iamsiriil/sc_musicengine/wiki/Range-Symbols)

## Description
MERange is primarily a range builder class. As such, it contains all the methods needed to create new ranges, including the primary constructor methods used by MENoteRange. MERange is also a subclass of __SequenceableCollection__. Many fundamental tools for interacting with ranges are defined in this class, which are then inherited by MENoteRange for user interaction. MERange and MENoteRange are collections of MENote objects.

> [!NOTE]
> MERange is a private class, meant to separate the logic behind range generation from the public interface provided by MENoteRange. As such, the user should use MENoteRange to generate ranges, and not MERange. All instance methods discussed in this file, and implemented at this level, are inherited by MENoteRange.