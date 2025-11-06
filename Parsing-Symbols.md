## Parsing Sequence

```mermaid
flowchart TD
 s1[/Input Symbol/]
 s2[Separate Root from Symbol]
 s1 --> s2
 s3[Test Root]
 s2 --> s3
 s4{Test Root}
 s3 --> s4 
 s5[Throw Error Message]
 s4 -->|Not Valid|s5
```