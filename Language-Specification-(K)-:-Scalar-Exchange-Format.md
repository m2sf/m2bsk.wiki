# Scalar Exchange Format (SXF) Version 1
Scalar Exchange Format (SXF) is used to facilitate type conversions between any two numeric types, including library defined types. An SXF record consists of a header and a payload block. Its size may either be 32 bytes (256 bits) or 64 bytes (512 bits).

## Basic SXF Record
A basic SXF record has a 1-byte header and a 31-byte (248 bits) payload block.

```text
 0x00      0x01                                                                
┌──────────┬────────────────────────────────────────────────────────────────────┐
│  Header  │                           Payload Data                             │
│ (1 Byte) │                       (31 Bytes / 248 Bits)                        │
└──────────┴────────────────────────────────────────────────────────────────────┘

Basic Header Bit Layout (Byte 0x00):
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 7 │ 6 │ 5 │ 4 │ 3 │ 2 │ 1 │ 0 │
└───┴───┴───┴───┴───┴───┴───┴───┘
  └─── Version ───┘   └───┘   └── Extension Flag (0 = 1B Header, 1 = 2B Header)
      (Bits 7-3)        Mode (Bits 2-1)
                         00 = Binary Cardinal
        Status           01 = Binary TwosComplement
    00000 = Failure      10 = Binary Scaled
                         11 = Decimal Packed
```

### Cardinal Payload
```text
Mode 00 - Binary Cardinal

 0x01                                                                  0x1F
┌───────────────────────────────────────────────────────────────────────┐
│              Contiguous, Unsegmented Raw Unsigned Binary              │
└───────────────────────────────────────────────────────────────────────┘
└─────────────────────────── 31 Bytes / 248 Bits ───────────────────────┘
 Maximum Capacity: 2^248 - 1 (74 Decimal Digits)
```

### Integer Payload
```text
Mode 01 - Binary Integer (Two's Complement)

 0x01                                                                  0x1F
┌───────────────────────────────────────────────────────────────────────┐
│              Contiguous, Unsegmented Signed Two's Complement          │
└───────────────────────────────────────────────────────────────────────┘
└─────────────────────────── 31 Bytes / 248 Bits ───────────────────────┘
 Maximum Range: -2^247 to (2^247 - 1)
```

### Floating-Point Payload
```text
Mode 10 - Binary Floating-Point

 0x01      0x02      0x03                                              0x1F
┌───┬─────────────────┬─────────────────────────────────────────────────┐
│ S │ Exponent (15b)  │           Unsigned Significand Matrix           │
└───┴─────────────────┴─────────────────────────────────────────────────┘
└─ Shared 16-bit Head ┘ └───────────── 29 Bytes / 232 Bits ─────────────┘
 Maximum Range: 2^16384 to (2^16384 - 1)
 Maximum Precision: ~70 Significant Decimal Digits
```

### Binary Coded Decimal Payload
```text
Mode 11 - Binary Decimal (Packed BCD)

 0x01      0x02      0x03                                              0x1F
┌───┬─────────────────┬─────────────────────────────────────────────────┐
│ S │ Scale (15 bits) │       58 Consecutively Packed BCD Digits        │
└───┴─────────────────┴─────────────────────────────────────────────────┘
└─ Shared 16-bit Head ┘ └─ 29 Bytes / 232 Bits (4 bits per BCD digit) ──┘
 Maximum Range: 10^16384 to (10^16384 - 1)
 Maximum Precision: Exactly 58 Decimal Digits
```

## Extended SXF Record
An extended SXF record has a 2-byte header and a 62-byte (496 bits) payload block.

```text
 0x00      0x01       0x02                                                            
┌─────────────────────┬─────────────────────────────────────────────────────────┐
│   Extended Header   │                Payload Data                             │
│      (2 Bytes)      │            (62 Bytes / 496 Bits)                        │
└─────────────────────┴─────────────────────────────────────────────────────────┘

Extension Header Bit Layout (Byte 0x01):
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 7 │ 6 │ 5 │ 4 │ 3 │ 2 │ 1 │ 0 │
└───┴───┴───┴───┴───┴───┴───┴───┘
  └───┘   └──── Reserved ─────┘ 
   Payload Size (Bits 7-6)
    00 =  496 Bits  10 = Reserved
    01 = Reserved   11 = Reserved
```

### Cardinal Payload
```text
0x02                                                                    0x3F
┌──────────────────────────────────────────────────────────────────────────┐
│              Contiguous, Unsegmented Raw Unsigned Binary                 │
└──────────────────────────────────────────────────────────────────────────┘
└────────────────────────── 62 Bytes / 496 Bits ───────────────────────────┘
Maximum Capacity: 2^496 - 1
```

### Integer Payload
```text
0x02                                                                    0x3F
┌──────────────────────────────────────────────────────────────────────────┐
│             Contiguous, Unsegmented Signed Two's Complement              │
└──────────────────────────────────────────────────────────────────────────┘
└────────────────────────── 62 Bytes / 496 Bits ───────────────────────────┘
Maximum Range: -2^495 to (2^495 - 1)
```

### Floating-Point Payload
```text
Mode 10 - Binary Floating-Point
 0x02 0x03 0x04                                                             0x3F
┌───┬─────────────────┬─────────────────────────────────────────────────────────┐
│ S │ Exponent (15b)  │               Unsigned Significand Matrix               │
└───┴─────────────────┴─────────────────────────────────────────────────────────┘
└─ Shared 16-bit Head ┘ └─────────────── 60 Bytes / 480 Bits ───────────────────┘
 Maximum Range: 2^16384 to (2^16384 - 1)
 Maximum Precision: ~144 Significant Decimal Digits
```

### Binary Coded Decimal Payload
```text
Mode 11 - Binary Decimal (Packed BCD)
 0x02 0x03 0x04                                                             0x3F
┌───┬─────────────────┬─────────────────────────────────────────────────────────┐
│ S │ Scale (15 bits) │              120 Consecutively Packed BCD Digits        │
└───┴─────────────────┴─────────────────────────────────────────────────────────┘
└─ Shared 16-bit Head ┘ └───── 60 Bytes / 480 Bits (4 bits per BCD digit) ──────┘
 Maximum Range: 10^16384 to (10^16384 - 1)
 Maximum Precision: Exactly 120 Decimal Digits
```