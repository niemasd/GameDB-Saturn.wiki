# Memory Map

|   Start  |    End   | Label                              |
| :------: | :------: | :--------------------------------- |
| `0x0000` | `0x000F` | Unknown                            |
| `0x0010` | `0x001F` | Hardware ID (`"SEGA SEGASATURN "`) |
| `0x0020` | `0x002F` | Manufacturer ID                    |
| `0x0030` | `0x0039` | Game ID                            |
| `0x003A` | `0x003F` | Version                            |
| `0x0040` | `0x0047` | Release Date (`YYYYMMDD`)          |
| `0x0048` | `0x004F` | Device Information                 |
| `0x0050` | `0x005F` | Target Area Symbols                |
| `0x0060` | `0x006F` | Compatible Peripheral              |
| `0x0070` | `0x00DF` | Game Title                         |
| `0x00E0` | `0x010F` | `DATA.LH`                          |

# Sources
* [Sega Retro](https://segaretro.org/images/c/c7/ST-TECH.pdf)