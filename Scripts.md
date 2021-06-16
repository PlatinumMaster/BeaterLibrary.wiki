Scripts, in both Generation IV and Generation V, are stored in a collection which we call `script containers`.

### Scripting Virtual Machine
To do.


### Binary structure
```C
struct ScriptCommand {
    u16 ID;
    byte[] Parameters;
}
struct ScriptData {
    ScriptCommand[] Commands;
}
struct ScriptContainer {
    // For each script container...
    ScriptData * RelativeScriptHeader;
    unsigned short StopCharacter = 0xFD13;
    ScriptData[] Scripts;
}
```

#### Script container header.
| Data Type | Name |
|-----------|-------|
| `unsigned integer[NumberOfScriptCommands]` | RelativeOffsetsToScriptData |
| `unsigned short` | HeaderStopCharacter |
---
### Script Plugins
Commands with the property `ID` ≥ `0x3E8`correspond to map header specific commands, stored in an overlay. We call these script plugins.

#### The plugin overlays, and what map headers they correspond to:
---
#### Overlay 50:
  - 66
  - 67
  - 68
  - 69
  - 70
  - 71
  - 72
  - 73
  - 74
  - 75
  - 76

#### Overlay 51:
  - 52

#### Overlay 52:
  - 140
  - 141
  - 142
  - 143
  - 144

#### Overlay 53:
  - 381

#### Overlay 54:
  - 241
  - 242
  - 243
  - 244
  - 245

#### Overlay 55 & Overlay 56:
  - 192

#### Overlay 55 & Overlay 57:
  - 193

#### Overlay 58 & Overlay 59:
  - 490
  - 491

#### Overlay 61:
  - 478
  - 479
  - 480
  - 481
  - 482
  - 483
  - 484
  - 485
  - 486
  - 487
  - 492
  - 493

#### Overlay 62:
  - 566
  - 567
  - 568
  - 574

#### Overlay 63:
  - 573

#### Overlay 64:
  - 561
  - 564
  - 553
  - 563
  - 558
  - 579
  - 580
  - 581
  - 582
  - 583

#### Overlay 65:
  - 1
  - 8
  - 20
  - 41
  - 65
  - 99
  - 109
  - 115
  - 122
  - 398
  - 407
  - 413
  - 425
  - 435
  - 443
  - 454
  - 460
  - 472
  - 602
  - 146

#### Overlay 66:
  - 604
  - 427
  - 139
  - 213

#### Overlay 67:
  - 465
  - 463
  - 474

#### Overlay 68:
  - 565
  - 614
  - 53


