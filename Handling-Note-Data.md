## Handling Note Accidentals in first midi octave

Given the reference data:

```supercollider
~names = ['C', 'D', 'E', 'F', 'G', 'A', 'B'];
~notes = [0, 2, 4, 5, 7, 9, 11]
```

we can:

### 1. Get the midi note from note name string

Given a string:

```supercollider
~note1 = "F#";
~note2 = "Eb";
```

We separate the note from the accidental

```supercollider
~note       = "F"; // ~note1[0]
~accidental = "#"; // ~note1[1..]
```

We get the size of ~accidental, which corresponds to how much we have to add to the ~midi value:

```supercollider
~accidental = ~accidental.size;
```

If the accidentals consist of flats we turn it into a negative number:

```supercollider
~accidental = ~accidental.size * -1;
```

We get the ~name index, and use it to match the corresponding midi note:

```supercollider
~index = ~names.indexOf(~note.asSymbol);
~midi  = ~notes[~index];
```

Finally we add the accidental value to the midi value:

```supercollider
~midi = ~midi + ~accidental;
```

Depending on whether accidental is positive or negative, this addition will work as an addition or subtraction.

### Complete examples

```supercollider
~note1 = "F#";

~note       = ~note1[0];   // F
~accidental = ~note1[1..]; // #

if (~accidental.includes($b) {
    ~accidental = ~accidental.size * -1;
} {
     ~accidental = ~accidental.size;     // value: 1
};

~index = ~names.indexOf(~note.asSymbol); // index: 3
~midi  = ~notes[~index];                 // midi note: 5

~midi = ~midi + accidental;              // midi note: 6

// F# = midi note 6
```

```supercollider
~note1 = "Eb";

~note       = ~note1[0];   // E
~accidental = ~note1[1..]; // b

if (~accidental.includes($b) {
    ~accidental = ~accidental.size * -1; // value: -1
} {
     ~accidental = ~accidental.size;
};

~index = ~names.indexOf(~note.asSymbol); // index: 2
~midi  = ~notes[~index];                 // midi note: 4

~midi = ~midi + accidental;              // midi note: 3

// Eb = midi note 3
```

### 2. Getting accidental from midi note and note name