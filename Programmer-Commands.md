These commands get information about the programmer, reset the programmer or update the firmware.

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [NoOp](#NoOp) | 0 | No Operation |
| [Version](#Version) | 1 | Get the version, board id and unique id |
| [Get Communication Buffer Size](#Get-Communication-Buffer-Size) | 2 | Get the maximum size command |
| [Get Number Of Ports](#Get-Number-Of-Ports) | 3 | Get the number of ports this programmer supports |
| [Reset](#Reset) | 4 | Reset the programmer |
| [Run Bootloader](#Run-Bootloader) | 5 | Switch execution to the bootloader |


## NoOp

This command does not perform any operation. The command contains just the minimum fields, the command size and command id. While the command is not expected to be sent, the reply can be used to reset any timeout timers.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (4)|
|2|command_id|uint|2|Command id (0)|

The reply contains no additional information. The error field will always be kNO_ERROR (0).
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (0)|
|4|error|int|2|The error response of the command (0)|

## Get Version

This command requests the return of the version, a product id, the serial number and the name of the programmer. The request contains just the minimum fields, the command size and command id.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (4)|
|2|command_id|uint|2|Command id (1)

The reply contains the product id (which is also the USB pid), the version of the firmware (major, minor, bug fix and build numbers) and the serial number which is an array of 4 uint32s. Optionally includes the name of the programmer. The error field will always be kNO_ERROR (0).
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (28+size_of_name)|
|2|command_id|uint|2|Command id that is being replied to (1)|
|4|error|int|2|The error response of the command (0)|
|6|product|uint|2|product number|
|8|major|uint|1|Major version number|
|9|minor|uint|1|Minor version number|
|10|bug|uint|1|Bug fix number|
|11|build|uint|1|Build number|
|12| serial_number |uint|16|Serial number|
|28|name|char|1*size_of_name|Name of the programmer|

## Get Communication Buffer Size

This command requests the maximum size of a command. The command contains just the minimum fields, the command size and command id.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (4)|
|2|command_id|uint|2|Command id (2)|

The reply contains the maximum command size that this programmer supports. The error field will always be kNO_ERROR (0).
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8)|
|2|command_id|uint|2|Command id that is being replied to (2)|
|4|error|int|2|The error response of the command (0)|
|6|packet_size|uint|2|the maximum size of the command in bytes|

## Get Number of Ports

This command requests the maximum size of a command. The command contains just the minimum fields, the command size and command id.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (4)|
|2|command_id|uint|2|Command id (3)|

The reply contains the number of ports that this programmer supports. The error field will always be kNO_ERROR (0).
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8)|
|2|command_id|uint|2|Command id that is being replied to (3)|
|4|error|int|2|The error response of the command (0)|
|6|number_of_ports|uint|2|the number of ports in this programmer|

## Reset

The reset command forces the programmer to reset itself. The reply will always be kNO_ERROR (0) then the programmer will reset itself.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (4)|

## Run Bootloader

The run bootloader command forces the programmer to switch execution to the bootloader. If the access code is incorrect the reply will contain the error kCOMMAND_FAILED_ERROR (3) otherwise it will contain kNO_ERROR (0) and the programmer jumps to the bootloader code.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (5)|
|4|access_code|uint|4|Access code to enable bootloader|
