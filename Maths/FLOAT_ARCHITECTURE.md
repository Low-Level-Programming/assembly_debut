# Floating-Point Architecture — Architecture

## 1. Floating-Point Representation

I decided to use a 64-bit representation of floats based on IEEE 754 Double Precision (which i studied in school).

### 1.1 Bit Distribution

The 64 bits are divided into three fields:

| Field | Number of bits | Bit positions |
|---|---|---|
| Sign | 1 | 63 |
| Exponent | 11 | 62–52 |
| Mantissa (Fraction) | 52 | 51–0 |
| **Total** | **64** | **63–0** |

### 1.2 Sign

- Size: 1 bit.
- Position: bit 63.
- `0` represents a positive number.
- `1` represents a negative number.

### 1.3 Exponent

- Size: 11 bits.
- Positions: bits 62 to 52.
- Uses a biased representation.
- Exponent bias: 1023.
- The actual exponent is calculated as:

E_real = E_stored - 1023


### 1.4 Mantissa

- Size: 52 bits.
- Positions: bits 51 to 0.
- Stores the fractional part of the significand.
- The leading bit is implicit and equal to 1, so no need to add it to the binary.

### 1.5 Bit Layout

```text
 63            62                  52 51                          0
+--------------+---------------------+----------------------------+
|      S       |       EXPONENT      |          MANTISSA          |
+--------------+---------------------+----------------------------+
|    1 bit     |       11 bits       |          52 bits           |
+--------------+---------------------+----------------------------+
```
