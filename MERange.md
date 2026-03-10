Source: [MERange.sc]()

See also: [MENoteRange](https://github.com/iamsiriil/sc_musicengine/wiki/MENoteRange), [MENote](https://github.com/iamsiriil/sc_musicengine/wiki/MENote), [MERegister](https://github.com/iamsiriil/sc_musicengine/wiki/MERegister), [Range Symbols](https://github.com/iamsiriil/sc_musicengine/wiki/Range-Symbols)

## Description
MERange is primarily a range builder class. As such, it contains all the methods needed to create new ranges, including the primary constructor methods used by MENoteRange. MERange is also a subclass of __SequenceableCollection__. Many fundamental tools for interacting with ranges are defined in this class, which are then inherited by MENoteRange for user interaction. MERange and MENoteRange are collections of MENote objects.

> [!NOTE]
> MERange is a private class, meant to separate the logic behind range generation from the public interface provided by MENoteRange. As such, the user should use MENoteRange to generate ranges, and not MERange. All instance methods discussed in this file, and implemented at this level, are inherited by MENoteRange.

## Class Methods

### MERange.new

```supercollider
MERange.new(input);
```

Creates a new MERange object. It also works as the primary constructor for MENoteRange.

#### Arguments:
___input___: The _input_ argument may take a string with the range symbol required (e.g.: _"Cmaj7"_, _"Em3P5"_, _"F#"_, etc.), or an integer size.

> [!NOTE]
> The integer instantiation is mostly meant to be used internally, in conjunction with the `MERange.with` method.

1. A string will return a collection of MENote objects based on the provided symbol.

> [!NOTE]
> For more information on how to write valid symbols, see page [Range Symbols](https://github.com/iamsiriil/sc_musicengine/wiki/Range-Symbols).

2. An integer will return an empty MERange object with the same number of slots available as the value provided.


#### Returns:
Depending on the MERange will return either a collection of MENote objects or an empty MERange object of specified size.

```supercollider
a = MENoteRange.new("F#-7"); // Returns collection of MENote objects
b = MENoteRange.new(40);     // Returns an empty MERange object with 40 available slots
```

---

### MERange.with

```supercollider
MERange.with(symbol ... args);
```

Creates a new MERange object from a preexisting collection of MENote objects.

#### Arguments:
___symbol___: A copy of the MESymbol object stored in MERange.

> [!NOTE]
> When a new range is created, the symbol used as __input__ is stored as a MESymbol object. MENoteRange includes a series of methods for accessing data from this object. By copying this object it is ensured that the symbol data is always accessible, even after the range has been manipulated.

___... args___: A collection of MENote objects to be used in the new MERange object.

#### Returns:
 A new MERange object.

## Instance Methods

### .notes


