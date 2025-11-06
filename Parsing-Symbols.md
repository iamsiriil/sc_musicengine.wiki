## Parsing Sequence

```mermaid
flowchart TD
 s0([START])
 s1[/Input Symbol/]
 s0 --> s1
 s2[Separate Root from Symbol]
 s1 --> s2
 s3[Test Root]
 s2 --> s3
 s4{Test Root}
 s3 --> s4 
 s5[Throw Error Message]
 s6{Check Register for User Defined Symbols}
 s4 -->|Is Not Valid|s5
 s4 -->|Is Valid|s6
 sE([STOP])
 s5 --> sE
 s7[Get Normalized Symbol]
 s8{Check Aliases Dictionary}
 s6 -->|Found|s7
 s6 -->|Not Found|s8
 s9[Get Normalized Symbol]
 s10[Break Symbol Into Degrees]
 s8 -->|Found|s9
 s8 -->|Not Found|s10
 s11{Test Degrees}
 s10 --> s11
 s12["Break Symbol Into Degrees (No Need For Testing)"]
 s7 --> s12
 s9 --> s12
 s13[Get Note and Name Offsets]
 s14[Throw Error Message]
 s15([STOP])
 s11 -->|Is Valid|s13
 s11 -->|Is Not Valid|s14
 s14 --> s15
 s12 --> s13
 s16([... Continue ...])
 s13 --> s16
```