# Conceptual hardware block diagram

```mermaid
flowchart TD
 PC[Python host] <--> ESP[ESP32 controller]
 DUT[Generic device under test] --> COND[Signal conditioning]
 COND --> ESP
 ESP --> DAC[Programmable analog stimulus]
 DAC --> DUT
 ESP --> REL[Fault simulation interface]
 REL --> DUT
 DUT --> SENSE[Current sensing interface]
 SENSE --> ESP
 PC <--> PROG[Compatible programming interface]
 PROG <--> DUT
 ESP --> UI[Operator indicators]
```

Functional relationships only. Arrows do not specify electrical connections, voltage levels or isolation boundaries. A regulated supply and appropriate protection are required. No proprietary schematic is included.
