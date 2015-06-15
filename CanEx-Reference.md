*This protocol extended on CAN 2.0B, Use extended frame format 29bit identifier*

#### Identifier[27:24]
CanEx Command Flags
- Request     0x1000000
- Response    0x2000000
- Broadcast   0x3000000
- Sync        0x4000000
- Heartbeat   0x7000000
- Extended    0x8000000

#### Identifier[23:12]
Source Device Id

#### Identifier[23:12]
Destination Device Id
0x000 indicates broadcast

```c
struct OdEntry
{
    uint16_t Index;
    uint8_t SubIndex;
    uint8_t Size;
    uint8_t val[];
}
```