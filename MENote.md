Source: [MENote.sc]()

See also: [MENoteRange](https://github.com/iamsiriil/sc_musicengine/wiki/MENoteRange), [MERange](https://github.com/iamsiriil/sc_musicengine/wiki/MERange), [MERegister](https://github.com/iamsiriil/sc_musicengine/wiki/MERegister), [Range Symbols](https://github.com/iamsiriil/sc_musicengine/wiki/Range-Symbols)

## Description
MENote encapsulates all note data (MIDI, frequency, degree, name, etc.) into a single object.

> [!NOTE]
MENote objects are not designed to be instantiated directly by the user, but to be instantiated internally when generating a MENoteRange. The user may then access them, via the MENoteRange object, and retrieve data using the methods described in this file.

## Class Methods