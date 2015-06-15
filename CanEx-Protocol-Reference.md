*This protocol extended on CAN 2.0B, Use extended frame format 29bit identifier*

#### Identifier[27:24]
CanEx Command Flags
- Request     0x1000000
- Response    0x2000000
- Broadcast   0x3000000
- Sync        0x4000000
- Heartbeat   0x7000000
- Extended    0x8000000 (combined with other command possibly)

#### Identifier[23:12]
Source Device Id

#### Identifier[23:12]
Destination Device Id
0x000 indicates broadcast

```c
enum SyncMode
{
	Trigger  = 0,
	AutoSync = 1
};
	
enum DeviceState
{
	Bootup = 0x00,
	Stopped = 0x04,
	Operational = 0x05,
	Preoperational = 0x7F
};

struct OdEntry
{
    uint16_t Index;
    uint8_t SubIndex;
    uint8_t Size;
    uint8_t val[];
};
```

#### Normal Message Data Structure
- Data[0-1] Index
- Data[2] Subindex (0: Read 1: Write)
- Data[3] Payload Length
- Data[4-7] Payload

#### Extended Message Data Structure
- Data[0] Segment Index
- Data[1-7] Payload

#### Sync Message Data Structure
- Data[0-1] Index
- Data[2]  0x00
- Data[3]  SyncMode

##### Special Sync Index: *SyncLive(0x01ff)*

Used for connection mechanism. When host send Synclive to devices, Devices start broadcasting heartbeat in specific interval. Once heartbeat of some device received, host send Synclive to this device again to stop heartbeat broadcasting and the device is registered by host.

***

