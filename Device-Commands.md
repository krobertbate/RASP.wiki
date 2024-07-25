The device is a construct that contains the communication parameters needed to talk to a physical device.

## Device Creation, Destruction, and Information Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Create Device](#create-device) | 210 | Create a device |
| [Destroy Device](#destroy-device) | 1000 | Destroy a previously created device |
| [Get Devices](#get-devices) | 211 | Get the current list of devices |

## Device Parameter Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Set Parameter](#Set-Parameter) | 1010 | Set a device parameter value |
| [Get Parameter](#Get-Parameter) | 1011 | Get a device parameter value |
| [Get Parameter Characteristics](#Get-Parameter-Characteristics) | 1012 | Get a device parameter characteristics |
| [Set Float Parameter](#Set-Float-Parameter) | 1013 | Set a device parameter floating-point value |
| [Get Float Parameter](#Get-Float-Parameter) | 1014 | Get a device parameter floating-point value |
| [Get Float Parameter Characteristics](#Get-Float-Parameter-Characteristics) | 1015 | Get a device floating-point parameter characteristics |
| [Set Array Parameter](#Set-Array-Parameter) | 1016 | Set a device parameter array value |
| [Get Array Parameter](#Get-Array-Parameter) | 1017 | Get a device parameter array value |
| [Get Array Parameter Characteristics](#Get-Array-Parameter-Characteristics) | 1018 | Get a device array parameter characteristics |

## Device Memory Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Read](#Read) | 1030 | Read memory locations from the device |
| [Read Field](#Read-Field) | 1031 | Read memory fields from the device |
| [Write](#Write) | 1032 | Write memory locations to the device |
| [Write Field](#Write-Field) | 1033 | Write memory fields to the device |
| [Write then Verify Write](#Write-And-Verify) | 1034 | Write memory locations to the device and then verify what was written |
| [Write Field then Verify Write](#Write-Field-And-Verify) | 1035 | Write memory fields to the device and then verify what was written |

## Device Output Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Read Device Output Voltage](#Read-Device-Output-Voltage) | 1040 | Read VOut voltage |
| [Read Device Output Digital](#Read-Device-Output-Digital) | 1041 | Read digital value from the device |
| [Read Device Output PWM](#Read-Device-Output-PWM) | 1042 | Read PWM from the device |
| [Read Device Output SENT](#Read-Device-Output-SENT) | 1043 | Read SENT value from the device |
| [Read Device Output SENT Slow Serial Data](#Read-Device-Output-SENT-Slow-Serial-Data) | 1044 | Read the SENT Slow Serial Data from the device |

## Create Device
Create a device and assign it a port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (210)|
|4|port|uint|2|Which port to connect the device to|

Possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has,  kTOOMANYDEVICESERROR if the adding this device would exceeds the capability of the programmer.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8)|
|2|command_id|uint|2|Command id that is being replied to (210)|
|4|error|int|2|The error response of the command|
|6|device_id|uint|2|The device id of the created device|

## Destroy Device
When the device is no longer needed, this command will remove it from the device table.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1000)|
|4|command_number|uint|2|Unique number to match command and the reply to a thread on the originating source|
|6|device_id|uint|2|Which device to destroy|

Possible errors in the reply are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8)|
|2|command_id|uint|2|Command id that is being replied to (1000)|
|4|command_number|uint|2|Unique number to match command and the reply to a thread on the originating source|
|6|error|int|2|The error response of the command|

## Get Devices
This command will return the devices from the device table in the programmer.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (211)|
|4|port|uint|2|Which port to connect the device to|

The error field will always be kNOERROR (0).
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (211)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of device ids|
|8|device_id|uint|2*count|Array of device ids|

## Device Parameter Commands
## Set Parameter
This command sets a uint or bool parameter.  A bool is false if it is 0 and true if it is not 0.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (1010)|
|4|device_id|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to set|
|8|value|uint|4|New parameter value|

The possible errors in the reply are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has, kUNKNOWNPARAMETERERROR for an unknown parameter and kBADPARAMETERVALUEERROR for a value which is not valid for the requested parameter or kOUTOFRANGEERROR for parameters that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1010)|
|4|error|int|2|The error response of the command|

## Get Parameter
This command returns a uint or bool parameter.  A bool is false if it is 0 and true if it is not 0.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1011)|
|4|device_id|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to get|

Possible errors in the reply are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has, kUNKNOWNPARAMETERERROR if the parameter is not one that is recognized.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1011)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|The parameter value|

## Get Parameter Characteristics
The get parameter characteristics command will return the parameter characteristics.
- Type will be 1 = range, 2 = enumeration, 3 = bit enumeration. 
- Count is the number of values in the values array. If the type is 1 (range) then there will be 2 values.
- Values are an array of values.
- Value_names is a string where each value can have a name that is separated by ‘;’.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (4)|
|2|command_id|uint|2|Command id (1012)|
|4|parameter|uint|2|Which parameter to get|

A possible error in the reply is kUNKNOWNPARAMETERERROR for an unknown parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12 + 4*count + length)|
|2|command_id|uint|2|Command id that is being replied to (1012)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|type|uint|2|The parameter characteristics type|
|10|count|uint|2|The number of entries|
|12|values|uint|4*count|The possible values or the range of values depending on the type|
| |value_names|char|length of string|The names of the values separated by a ‘;’|

## Set Float Parameter
This command sets a floating-point parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (1013)|
|4|device_id|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to set|
|8|value|float|4|New parameter value|

The possible errors in the reply are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has, kUNKNOWNPARAMETERERROR for an unknown parameter and kBADPARAMETERVALUEERROR for a value which is not valid for the requested parameter or kOUTOFRANGEERROR for parameters that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1013)|
|4|error|int|2|The error response of the command|

## Get Float Parameter
This command returns a floating-point parameter value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1014)|
|4|device|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to get|

Possible errors in the reply are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has, kUNKNOWNPARAMETERERROR if the parameter is not one that is recognized.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1014)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|float|4|The parameter value|

## Get Float Parameter Characteristics
The get parameter characteristics command will return the current parameter characteristics.
- Type will be 1 = range, 2 = enumeration, 3 = bit enumeration. 
- Count is the number of values in the values array. If the type is 1 (range) then there will be 2 values.
- Values are an array of values.
- Value_names is a string where each value can have a name that is separated by ‘;’.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1015)|
|4|parameter|uint|2|Which parameter to get|

A possible error in the reply is kUNKNOWNPARAMETERERROR for an unknown parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12 + 4*count + length)|
|2|command_id|uint|2|Command id that is being replied to (1015)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|type|uint|2|The parameter characteristics type|
|10|count|uint|2|The number of entries|
|12|values|float|4*count|The possible values or the range of values depending on the type|
| |value_names|char|length of string|The names of the values separated by a ‘;’|

## Set Array Parameter
This command sets a uint array parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12+(4* value_length))|
|2|command_id|uint|2|Command id (1016)|
|4|device_id|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to set|
|8|value_length|uint|2|Length of the array|
|10|unused|uint|2|Unused|
|12|value|uint|4* value_length|New parameter value|

Possible errors in the reply are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has, kUNKNOWNPARAMETERERROR if the parameter is not one that is recognized and kOUTOFMEMORYERROR if the array is too large.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1016)|
|4|error|int|2|The error response of the command|

## Get Array Parameter
This command returns a uint array parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1017)|
|4|device|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to get|

Possible errors in the reply are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has, kUNKNOWNPARAMETERERROR if the parameter is not one that is recognized.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8 + (4* value_length))|
|2|command_id|uint|2|Command id that is being replied to (1017)|
|4|error|int|2|The error response of the command|
|6|value_length|uint|2|Length of the array|
|8|value|uint|4* value_length|The parameter value|

## Get Array Parameter Characteristics
The get parameter characteristics command will return the desired parameter characteristics.
- Type will be 1 = range. 
- Count is the number of values in the values array. There will be 4 values. The first 2 are the minimum and maximum number of items in the array and the second 2 are the minimum and maximum values that can be put into the array.
- Values are an array of values.
- Value_names will be empty.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1018)|
|4|parameter|uint|2|Which parameter to get|

A possible error in the reply is kUNKNOWNPARAMETERERROR for an unknown parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (28)|
|2|command_id|uint|2|Command id that is being replied to (1018)|
|4|error|int|2|The error response of the command|
|6|type|uint|2|The parameter characteristics type|
|8|unused|uint|2|Unused|
|10|count|uint|2|The number of entries|
|12|values|uint|16|values[0] = minimum number of items<br>values[1] = maximum number of items<br>values[2] = minimum value of item<br>values[3] = maximum value of item|

## Parameter Values
Not all programmers will implement all parameters.

### Device Parameter Values

| Name | Value | Description |
| ---- | ----- | ----------- |
| DeviceProtocol | 0 | Protocol used by the device (uint)<br>0 = no protocol<br>1 = Manchester <br>2 = SPI<br>3 = I2C |
| DeviceDelayAfterPowerOn | 1 | Delay before commands at power-up in seconds (float) |
| DevicePowerUpPrologueWriteAddresses  | 2  | Where to write during the power up prologue (uint[])  |
| DevicePowerUpPrologueWriteValues  | 3  | What to write during the power up prologue (uint[])  |
| DevicePowerUpPrologueReadAddresses  | 4  | Where to read during the power up prologue (uint[])  |
| DevicePowerUpPrologueReadValues  | 5  | What to read during the power up prologue (uint[])  |
| DevicePowerUpPrologueReadMasks  | 6 | What to mask off the read during the power up prologue (uint[])  |
| DevicePowerUpEpilogueWriteAddresses  | 7  | Where to write during the power up epilogue (uint[])  |
| DevicePowerUpEpilogueWriteValues  | 8  | What to write during the power up epilogue (uint[])  |
| DevicePrologueWriteAddresses | 9 | Where to write during the prologue (uint[]) |
| DevicePrologueWriteValues | 10 | What to write during the prologue (uint[]) |
| DevicePrologueReadAddresses | 11 | Where to read during the prologue (uint[]) |
| DevicePrologueReadValues | 12 | What to read during the prologue (uint[]) |
| DevicePrologueReadMasks | 13 | What to mask off of the read during the prologue (uint[]) |
| DeviceEpilogueWriteAddresses | 14 | Where to write during the epilogue (uint[]) |
| DeviceEpilogueWriteValues | 15 | What to write during the epilogue (uint[]) |
| DeviceLowestEEPROMAddress | 16 | The lowest EEPROM address (uint) |
| DeviceHighestEEPROMAddress | 17 | The highest EEPROM address (uint) |
| DeviceDelayAfterEEPROMWrite | 18 | Delay after EEPROM writes in seconds (float) |
| DeviceOutputReadAddress | 19 | Where to read the digital output (uint) |
| DeviceOutputIsSigned | 20 | If the digital output is signed (bool) |
| DeviceOutputReadMask | 21 | What bits to read for the digital output (uint) |
| DeviceHasIndirectMemory | 22 | Device has indirect memory (bool) |
| DeviceIndirectReadAddressRegister | 23 | The indirect read address (uint) |
| DeviceIndirectReadAddressMask | 24 | The read address mask (uint) |
| DeviceIndirectReadDataRegister | 25 | The read data register (uint) |
| DeviceIndirectReadDataDirection | 26 | True if the LSB is the lowest address (bool) |
| DeviceIndirectReadControlRegister | 27 | The read data control register (uint) |
| DeviceIndirectReadCommand | 28 | The read data command (uint) |
| DeviceIndirectReadStatusRegister | 29 | The read data status register (uint) |
| DeviceIndirectReadStatusMask | 30 | The read data status mask (uint) |
| DeviceIndirectReadStatus | 31 | The read data status (uint) |
| DeviceIndirectWriteAddressRegister | 32 | The indirect write address (uint) |
| DeviceIndirectWriteAddressMask | 33 | The write address mask (uint) |
| DeviceIndirectWriteDataRegister | 34 | The write data register (uint) |
| DeviceIndirectWriteDataDirection | 35 | True if the LSB is the lowest address (bool) |
| DeviceIndirectWriteControlRegister | 36 | The write data control register (uint) |
| DeviceIndirectWriteCommand | 37 | The write data command (uint) |
| DeviceIndirectWriteStatusRegister | 38 | The write data status register (uint) |
| DeviceIndirectWriteStatusMask | 39 | The write data status mask (uint) |
| DeviceIndirectWriteStatus | 40 | The write data status (uint) |
| DeviceIndirectMemoryWidth | 41 | Width of the indirect memory to be read or written (uint) |
| DeviceIndirectMemoryMask | 42 | Mask used when verifying a write to an indirect memory location (uint) |
| DeviceDirectMemoryAccessAddressType | 43 | What the increment is when addressing the data registers of the direct memory (uint)<br>0 = 1 (register addressed)<br>1 = 2 (byte addressed)<br>2 = 3 (word addressed) |
| DeviceDirectMemoryWidth | 44 | Width of a data register to be directly read or written (uint) |
| DeviceDirectMemoryMask | 45 | Mask used when verifying a write to a direct memory location (uint) |
| DeviceInput | 46 | Where the device input (Analog, PWM, SENT) is received (uint)<br>0 = None<br>1 = VOut<br>2 = Icc<br>32-63 = Analog Input<br>64-96 = Digital Input |

### Manchester Parameter Values
| Name | Value | Description
| ---- | ----- | ----------- |
| ManchesterSyncSize | 2000 | Size of the initial sync in commands or replies in bits (uint) |
| ManchesterCommandSize | 2001 | Size of the command in a read or write command in bits (uint) |
| ManchesterIDSize | 2002 | Size of the ID in a read or write command in bits (uint) |
| ManchesterFieldSelectSize | 2003 | Size of the field select in a read or write command in bits (uint) |
| ManchesterAddressSize | 2004 | Size of the address in a read or write command in bits (uint) |
| ManchesterReadDataSize | 2005 | Size of the read data in a read response in bits (uint) |
| ManchesterWriteDataSize | 2006 | Size of the write data in a write command in bits (uint) |
| ManchesterStatusSize | 2007 | Size of the status in a read response in bits (uint) |
| ManchesterCRCSize | 2008 | Size of the CRC in commands or replies in bits (uint) |
| ManchesterCommandOutput | 2009 | Where the Manchester command is applied (uint)<br>0 = None<br>1 = Vcc<br>2 = VOut<br>32-63 = Analog Output<br>64-96 = Digital Output |
| ManchesterResponseInput | 2010 | Where the Manchester input is received (uint)<br>0 = None<br>1 = VOut<br>2 = Icc<br>32-63 = Analog Input<br>64-96 = Digital Input |
| ManchesterCommandEnableType | 2011 | Which method is needed for enabling communication with the device (uint)<br>0 = None<br>1 = Raise Vcc<br>2 = Stomp<br>3 = SENT Stomp<br>4 = Trigger SENT and Stomp<br>5 = Assert GPIO<br>6 = Pulse GPIO |
| ManchesterDelayAfterCommandEnable | 2012 | Delay before first command after raising Vcc to command enable voltage in seconds (float) |
| ManchesterCommandEnableVccVoltage | 2013 | Voltage to raise Vcc to when performing command enable (float) |
| ManchesterCommandEnableVOutLevel | 2014 | Logical State to raise VOut to when performing command enable (bool) |
| ManchesterHandlesMultipleCommands | 2015 | Set to true if multiple commands can be sent without cycling program enable (bool) |
| ManchesterHasWriteResponse | 2016 | True if the device has a write response. Only useful for EEPROM writes (bool) |
| ManchesterWriteResponseLevel | 2017 | Logical State the output transitions to for the write response 0 = high -> low, 1 = low -> high (bool) |
| ManchesterBitRate | 2018 | Bit rate in bits per second (uint) |
| ManchesterSlewRate | 2019 | Slew rate in volts per microseconds (float) |
| ManchesterHighLevelVoltage | 2020 | Manchester high voltage (float) |
| ManchesterLowLevelVoltage | 2021 | Manchester low voltage (float) |
| ManchesterTriggerWidth | 2022 | Trigger Width in seconds (float) |
| ManchesterTriggerDelayWidth | 2023 | Delay after Trigger in seconds (float) |
| ManchesterStompWidth | 2024 | Stomp Width in seconds (float) |
| ManchesterStompDelayWidth | 2025 | Delay after Stomp in seconds (float) |
| ManchesterLowBeforeCommandWidth | 2026 | Low before command Width in seconds (float) |
| ManchesterBitTimesBeforeCommand | 2027 | Number of bit times low before the command (uint) |
| ManchesterBitTimesAfterCommand | 2028 | Number of bit times low after the command (uint) |
| ManchesterDelayBetweenCommands | 2029 | Delay in seconds between commands (float) |
| ManchesterCommandRetries | 2030 | Number of Command Retries. Commands are retried if reads fail or writes do not get a write response (uint) |
| ManchesterCommunicationEnableFlag | 2031 | The GPIO bit that is set when communication is desired with the device. 0-31 (uint) |
| ManchesterCommunicationEnableFlagActiveState | 2032 | The active state of the GPIO bit when communication is desired with the device. (bool) |
| ManchesterID | 2033 | Manchester ID (uint) |
| ManchesterFieldSelect | 2034 | Field select value (uint) |
| ManchesterHoldCommunicationEnable | 2035 | Manchester hold communication enable (bool) |

### SENT Parameter Values
| Name | Value | Description |
| ---- | ----- | ----------- |
| SENTNumberOfNibbles | 4000 | Number of nibbles in sent message (uint) |
| SENTTickTime | 4001 | Tick time in seconds (float) |
| SENTIncludeSCNInCRC | 4002 | Include the status and control nibble in the CRC (bool) |
| SENTType | 4003 | Type of SENT (uint)<br>0 = Streaming SENT<br>1 = Triggered SENT<br>2 = Addressable SENT<br>3 = Sequential SENT |
| SENTSensorID | 4004 | Sensor id (uint) |
| SENTMaxSensorID | 4005 | Maximum sensor id (uint) |
| SENTTriggerWidth | 4006 | TSENT Trigger Width in ticks (uint) |
| SENTAuxPulseWidth | 4007 | ASENT and SSENT F_AUX Pulse Width in ticks (uint) |
| SENTAddressPulseWidth | 4008 | ASENT IncAdr Pulse Width in ticks and does not include the 5 tick low period (uint) |
| SENTSlowSerialDataMode | 4009 | The slow serial data mode (uint)<br>0 = Standard<br>1 = Extended |
| SENTSyncPulseWidth | 4010 | SSENT F_SYNC Pulse Width in ticks (uint) |
| SENTOutputPulseWidth | 4011 | ASENT and SSENT F_OUTPUT Pulse Width in ticks (uint) |
| SENTSamplePulseWidth | 4012 | ASENT and SSENT F_SAMPLE Pulse Width in ticks (uint) |
| SENTPausePulse | 4013 | Is there a pause pulse when streaming SENT (bool) |

## Device Memory Addresses
These commands are high level commands performing reads and writes of the memory of a device. In order for these commands to succeed, the protocol must be set and the protocol parameters must match what the device is expecting.
If a hardware error affects the Vcc of the port then the kVCCHARDWAREERROR will be returned.
If the device protocol is set to I2C and a hardware error affects the I2C of the port then the kI2CHARDWAREERROR will be returned.
If the device protocol is set to Manchester and ManchesterResponseInput is 1 or ManchesterCommandOutput is 2 or 3 and a hardware error affects the Vout of the port then the kVOUTHARDWAREERROR will be returned.
If the device protocol is set to SPI and a hardware error affects the SPI of the port then the kSPIHARDWAREERROR will be returned.
A memory address is a 32-bit unsigned number where the lower 24 bits are the address and the upper 8 bits are flags which describe the access. The flags are described in the table below.
|Bit Name|Bit Number(s)|Description|
|-|-|
|WriteOnly|31|When true, the memory location is write only, it does not respond to a read so just return a 0.|
|MemorySpace|30|0 = direct memory access<br>1 = indirect memory access|
|WriteMode|29|0 = default write mode<br>1 = don’t increment address between natural writes|
|Reserved|28:24|Currently unused but reserved for future purposes|

Possible errors in all the replys are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has, kCOMMUNICATIONPROTOCOLNOTSETERROR if the communication protocol is not set, kBADCOMMUNICATIONPROTOCOLERROR if the protocol is not one where the read or write device memory is supported, kUNITIALIZEDERROR if a required device memory parameter is not set.
In order for the read and write memory commands to correctly execute, a number of memory parameters need to be set. DeviceDirectMemoryWidth sets the size of a direct memory read or write. When a device has only direct memory then DeviceNumberOfIndirectMemories needs to be set to 0 otherwise it needs to be set to the number of indirect memories. If there are indirect memories then the following parameters need to be set: DeviceIndirectMemoryWidth , DeviceIndirectReadAddressRegister, DeviceIndirectReadAddressMask, DeviceIndirectReadDataRegister, DeviceIndirectReadDataWidth, DeviceIndirectReadDataDirection, DeviceIndirectReadControlRegister, DeviceIndirectReadCommand, DeviceIndirectReadStatusRegister, DeviceIndirectReadStatusMask, DeviceIndirectReadStatus, DeviceIndirectWriteAddressRegister, DeviceIndirectWriteAddressMask, DeviceIndirectWriteDataRegister, DeviceIndirectWriteDataWidth, DeviceIndirectWriteDataDirection, DeviceIndirectWriteControlRegister, DeviceIndirectWriteCommand, DeviceIndirectWriteStatusRegister, DeviceIndirectWriteStatusMask, DeviceIndirectWriteStatus and DeviceIndirectMemoryMask..

## Read Device Memory

Read the list of device memory addresses.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(4*count))|
|2|command_id|uint|2|Command id (1020)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to read|
|8|addresses|uint|4* count|Addresses to read|

Possible errors in the reply are kCRCERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREADTIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTREADTIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kGENERICREADERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(8*count))|
|2|command_id|uint|2|Command id that is being replied to (1020)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were read|
|8|item|struct|8 * count|Read response for each address|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|error|int|2|The error response of the read from that address|
|2|status|uint|2|The status of the read from that address|
|4|value|uint|4|Value read from the address|

## Read Device Field

Read the list of device fields. If multiple fields are at the same memory address, then only one memory read should be done for those fields.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(8*count))|
|2|command_id|uint|2|Command id (1021)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to read|
|8|item|struct|8 * count|Field addresses to read|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to read|
|4|high_bit|uint|2|Most significant bit of the field|
|6|low_bit|uint|2|Least significant bit of the field|

Possible errors in the reply are kCRCERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREADTIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTREADTIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kGENERICREADERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(8 * count))|
|2|command_id|uint|2|Command id that is being replied to (1021)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were read|
|8|item|struct|8 * count|Read response for each address|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|error|int|2|The error response of the read from that address|
|2|error|int|2|The status response of the read from that address|
|4|value|uint|4|Value read from the field right justified|

## Write Device Memory

Write the list of values to the device memory addresses.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(8*count))|
|2|command_id|uint|2|Command id (1022)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to write|
|8|item|struct|8* count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written|

Possible errors in the reply are kEEPROMWRITEDISABLEDERROR if EEPROM write are disabled , kWRITETIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTWRITETIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kGENERICWRITEERROR when the write fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (1022)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

## Write Device Field

Read the memory addresses from the device, fill in the field values then write the address back to the device.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(12*count))|
|2|command_id|uint|2|Command id (1023)|
|6|device_id|uint|2|Which device to perform command on|
|8|count|uint|2|Number of addresses to write|
|10|item|struct|12*count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written (right justified)|
|8|high_bit|uint|2|Most significant bit of the field|
|10|low_bit|uint|2|Least significant bit of the field|

Possible errors in the reply are kCRCERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kEEPROMWRITEDISABLEDERROR if EEPROM write are disabled, kREADTIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTREADTIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kGENERICREADERROR when the read fails. Other possible errors in the reply are kWRITETIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTWRITETIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kGENERICWRITEERROR when the write fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (1023)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

## Write Device Memory and Verify

Write the list of values to the device memory addresses then read them back and verify that the writes were performed correctly. When verifying direct memory locations, use the parameter kDeviceDirectMemoryMask to mask out the ECC bits and for indirect memory use the parameter kDeviceIndirectMemoryMask.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(8*count))|
|2|command_id|uint|2|Command id (1024)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to write|
|8|item|struct|8*count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written|

Possible errors in the reply are kNOTVERIFIEDERROR if the memory read does not match what was written, kEEPROMWRITEDISABLEDERROR if EEPROM write are disabled, kWRITETIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTWRITETIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kGENERICWRITEERROR when the write fails. Other possible errors in the reply are kCRCERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREADTIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTREADTIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kGENERICREADERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (1024)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

## Write Device Field and Verify

Read the memory addresses from the device, fill in the field values then write the address back to the device then read the memory address back from the device and verify that the field values were correctly written.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(12*count))|
|2|command_id|uint|2|Command id (1025)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to write|
|8|item|struct|12*count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written (right justified)|
|8|high_bit|uint|2|Most significant bit of the field|
|10|low_bit|uint|2|Least significant bit of the field|

Possible errors in the reply are kNOTVERIFIEDERROR if the memory read does not match what was written, kEEPROMWRITEDISABLEDERROR if EEPROM write are disabled, kWRITETIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTWRITETIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kGENERICWRITEERROR when the write fails. Other possible errors in the reply are kCRCERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREADTIMEOUTERROR if the device did not respond in a timely manner, kINDIRECTREADTIMEOUTERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kGENERICREADERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (1025)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

## Device Output Commands

The device output commands will read from the device and return the read value.
Possible errors in all of the replys are kINVALIDDEVICEERROR when the device is not one in the device table this programmer has.

## Read Device Output Voltage
Read the voltage on device input.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1030)|
|4|device_id|uint|2|Which device to perform command on|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1030)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|float|4|Voltage read|

## Read Device Output Digital
Perform a memory read of the device digital output address.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1031)|
|4|device_id|uint|2|Which device to perform command on|

Errors are the same as the Read memory command.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1031)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|int|4|Digital Data read|

## Read Device Output PWM
Read the duty cycle and frequency on VOut.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1032)|
|4|device_id|uint|2|Which device to perform command on|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (16)|
|2|command_id|uint|2|Command id that is being replied to (1032)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|duty_cycle|float|4|Duty Cycle read|
|12|frequency|float|4|Frequency of the duty cycle|

## Read Device Output SENT
Read a SENT message on VOut. If the SENT mode is TSENT or SSENT, then send the trigger then read the SENT message, if the SENT mode is ASENT then send the addressing pulse and read the SENT message. If the parameter SENTType is 2 or higher than if there is a hardware error affecting Vout the command will return kVOUTHARDWAREERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1033)|
|4|device_id|uint|2|Which device to perform command on|

Possible errors are kCRCERROR if the SENT message fails the CRC check, kTIMEOUTERROR if the SENT message is not received in a timely manner.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1033)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|SENT message read|

## Read Device Output SENT Slow Serial Data
Read a SENT slow serial data on VOut. If the SENT mode is TSENT or SSENT, then send the trigger then read the SENT message, if the SENT mode is ASENT then send the addressing pulse and read the SENT message. The slow serial data is contained in a number of SENT messages, so the required number of messages are read to construct the slow serial data. If the parameter SENTType is 2 or higher than if there is a hardware error affecting Vout the command will return kVOUTHARDWAREERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1034)|
|4|device_id|uint|2|Which device to perform command on|

Possible errors are kCRCERROR if one of the SENT message fails the CRC check, kTIMEOUTERROR if one of the SENT messages is not received in a timely manner.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1034)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|SENT Slow Serial Data read|
