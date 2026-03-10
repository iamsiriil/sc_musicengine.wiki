Source: [MENote.sc]()

See also: [MENoteRange](), [MERange](), [MERegister](), [RangeSymbols]()

## Description
MENote encapsulates all note data (MIDI, frequency, degree, name, etc.) into a single object.

> [!NOTE]
MENote objects are not designed to be instantiated directly by the user, but to be instantiated internally when generating a MENoteRange. The user may then access them, via the MENoteRange object, and retrieve data using the methods described in this file.

## Class Methods