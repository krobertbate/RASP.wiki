The device is a construct that contains the communication parameters needed to talk to a physical device.

## Device Creation, Destruction, and Information Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Create Device](#create-device) | 2030 | Create a device |
| [Destroy Device](#destroy-device) | 2000 | Destroy a previously created device |
| [Get Devices](#get-devices) | 2031 | Get the current list of devices |

### Create Device
Create a device and assign it to a port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2030)|
|4|port|uint|2|Which port to perform command on|

Possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kTOO_MANY_DEVICES_ERROR if there are already the maximum number of devices on the port or the programmer.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8)|
|2|command_id|uint|2|Command id that is being replied to (2030)|
|4|error|int|2|The error response of the command|
|6|device_id|uint|2|The device id created|

### Destroy Device
When the device is no longer needed, this command will remove it from the port and the programmer.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2000)|
|4|device_id|uint|2|Which device to destroy|

Possible errors in the reply are kINVALID_DEVICE_ERROR when the device is not one this programmer has.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (2000)|
|4|error|int|2|The error response of the command|

### Get Port Devices
Return an array of device ids that are assigned to a port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2031)|
|4|port|uint|2|Which port to perform command on|

Possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+2*count)|
|2|command_id|uint|2|Command id that is being replied to (2031)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|The number of devices|
|8|device_ids|uint|2*count|The device ids|

## Device Parameter Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Set Device Parameter](#Set-Device-Parameter) | 2010 | Set a device parameter value |
| [Get Device Parameter](#Get-Device-Parameter) | 2011 | Get a device parameter value |
| [Get Device Parameter Characteristics](#Get-Device-Parameter-Characteristics) | 2012 | Get a device parameter characteristics |
| [Set Device Float Parameter](#Set-Device-Float-Parameter) | 2013 | Set a device parameter floating-point value |
| [Get Device Float Parameter](#Get-Device-Float-Parameter) | 2014 | Get a device parameter floating-point value |
| [Get Device Float Parameter Characteristics](#Get-Device-Float-Parameter-Characteristics) | 2015 | Get a device floating-point parameter characteristics |
| [Set Device Array Parameter](#Set-Device-Array-Parameter) | 2016 | Set a device parameter array value |
| [Get Device Array Parameter](#Get-Device-Array-Parameter) | 2017 | Get a device parameter array value |
| [Get Device Array Parameter Characteristics](#Get-Device-Array-Parameter-Characteristics) | 2018 | Get a device array parameter characteristics |

### Set Parameter
This command sets a uint or bool parameter.  A bool is false if it is 0 and true if it is not 0.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (1010)|
|4|device_id|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to set|
|8|value|uint|4|New parameter value|

The possible errors in the reply are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has, kUNKNOWN_PARAMETER_ERROR for an unknown parameter and kBAD_PARAMETER_VALUE_ERROR for a value which is not valid for the requested parameter or kPARAMETER_VALUE_OUT_OF_RANGE_ERROR for parameters that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1010)|
|4|error|int|2|The error response of the command|

### Get Parameter
This command returns a uint or bool parameter.  A bool is false if it is 0 and true if it is not 0.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1011)|
|4|device_id|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to get|

Possible errors in the reply are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has, kUNKNOWN_PARAMETER_ERROR if the parameter is not one that is recognized.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1011)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|The parameter value|

### Get Parameter Characteristics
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

A possible error in the reply is kUNKNOWN_PARAMETER_ERROR for an unknown parameter.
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

### Set Float Parameter
This command sets a floating-point parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (1013)|
|4|device_id|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to set|
|8|value|float|4|New parameter value|

The possible errors in the reply are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has, kUNKNOWN_PARAMETER_ERROR for an unknown parameter and kBAD_PARAMETER_VALUE_ERROR for a value which is not valid for the requested parameter or kOUTOFRANGEERROR for parameters that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1013)|
|4|error|int|2|The error response of the command|

### Get Float Parameter
This command returns a floating-point parameter value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1014)|
|4|device|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to get|

Possible errors in the reply are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has, kUNKNOWN_PARAMETER_ERROR if the parameter is not one that is recognized.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1014)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|float|4|The parameter value|

### Get Float Parameter Characteristics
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

A possible error in the reply is kUNKNOWN_PARAMETER_ERROR for an unknown parameter.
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

### Set Array Parameter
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

Possible errors in the reply are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has, kUNKNOWN_PARAMETER_ERROR if the parameter is not one that is recognized and kOUTOFMEMORYERROR if the array is too large.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1016)|
|4|error|int|2|The error response of the command|

### Get Array Parameter
This command returns a uint array parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1017)|
|4|device|uint|2|Which device to perform command on|
|6|parameter|uint|2|Which parameter to get|

Possible errors in the reply are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has, kUNKNOWN_PARAMETER_ERROR if the parameter is not one that is recognized.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8 + (4* value_length))|
|2|command_id|uint|2|Command id that is being replied to (1017)|
|4|error|int|2|The error response of the command|
|6|value_length|uint|2|Length of the array|
|8|value|uint|4* value_length|The parameter value|

### Get Array Parameter Characteristics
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

A possible error in the reply is kUNKNOWN_PARAMETER_ERROR for an unknown parameter.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (28)|
|2|command_id|uint|2|Command id that is being replied to (1018)|
|4|error|int|2|The error response of the command|
|6|type|uint|2|The parameter characteristics type|
|8|unused|uint|2|Unused|
|10|count|uint|2|The number of entries|
|12|values|uint|16|values[0] = minimum number of items<br>values[1] = maximum number of items<br>values[2] = minimum value of item<br>values[3] = maximum value of item|

### Parameter Values
Not all programmers will implement all parameters.

#### Device Parameter Values

| Name | Value | Description |
| ---- | ----- | ----------- |
| kDEVICE_PROTOCOL_PARAMETER | 0 | Protocol used by the device (uint)<br>0 = kNO_DEVICE_PROTOCOL<br>1 = kMANCHESTER_DEVICE_PROTOCOL <br>2 = kSPI_DEVICE_PROTOCOL<br>3 = kI2C_DEVICE_PROTOCOL |
| kDEVICE_DELAY_AFTER_POWER_ON_PARAMETER | 1 | Delay before commands at power-up in seconds (float) |
| kDEVICE_POWER_UP_PROLOGUE_WRITE_ADDRESSES_PARAMETER  | 2  | Where to write during the power up prologue (uint[])  |
| kDEVICE_POWER_UP_PROLOGUE_WRITE_VALUES_PARAMETER  | 3  | What to write during the power up prologue (uint[])  |
| kDEVICE_POWER_UP_PROLOGUE_READ_ADDRESSES_PARAMETER  | 4  | Where to read during the power up prologue (uint[])  |
| kDEVICE_POWER_UP_PROLOGUE_READ_VALUES_PARAMETER  | 5  | What to read during the power up prologue (uint[])  |
| kDEVICE_POWER_UP_PROLOGUE_READ_MASKS_PARAMETER  | 6 | What to mask off the read during the power up prologue (uint[])  |
| kDEVICE_POWER_UP_EPILOGUE_WRITE_ADDRESSES_PARAMETER  | 7  | Where to write during the power up epilogue (uint[])  |
| kDEVICE_POWER_UP_EPILOGUE_WRITE_VALUES_PARAMETER  | 8  | What to write during the power up epilogue (uint[])  |
| kDEVICE_PROLOGUE_WRITE_ADDRESSES_PARAMETER | 9 | Where to write during the prologue (uint[]) |
| kDEVICE_PROLOGUE_WRITE_VALUES_PARAMETER | 10 | What to write during the prologue (uint[]) |
| kDEVICE_PROLOGUE_READ_ADDRESSES_PARAMETER | 11 | Where to read during the prologue (uint[]) |
| kDEVICE_PROLOGUE_READ_VALUES_PARAMETER | 12 | What to read during the prologue (uint[]) |
| kDEVICE_PROLOGUE_READ_MASKS_PARAMETER | 13 | What to mask off of the read during the prologue (uint[]) |
| kDEVICE_EPILOGUE_WRITE_ADDRESSES_PARAMETER | 14 | Where to write during the epilogue (uint[]) |
| kDEVICE_EPILOGUE_WRITE_VALUES_PARAMETER | 15 | What to write during the epilogue (uint[]) |
| kDEVICE_LOWEST_EEPROM_ADDRESS_PARAMETER | 16 | The lowest EEPROM address (uint) |
| kDEVICE_HIGHEST_EEPROM_ADDRESS_PARAMETER | 17 | The highest EEPROM address (uint) |
| kDEVICE_DELAY_AFTER_EEPROM_WRITE_PARAMETER | 18 | Delay after EEPROM writes in seconds (float) |
| kDEVICE_OUTPUT_READ_ADDRESS_PARAMETER | 19 | Where to read the digital output (uint) |
| kDEVICE_OUTPUT_IS_SIGNED_PARAMETER | 20 | If the digital output is signed (bool) |
| kDEVICE_OUTPUT_READ_MASK_PARAMETER | 21 | What bits to read for the digital output (uint) |
| kDEVICE_HAS_INDIRECT_MEMORY_PARAMETER | 22 | Device has indirect memory (bool) |
| kDEVICE_INDIRECT_READ_ADDRESS_REGISTER_PARAMETER | 23 | The indirect read address (uint) |
| kDEVICE_INDIRECT_READ_ADDRESS_MASK_PARAMETER | 24 | The read address mask (uint) |
| kDEVICE_INDIRECT_READ_DATA_REGISTER_PARAMETER | 25 | The read data register (uint) |
| kDEVICE_INDIRECT_READ_DATA_DIRECTION_PARAMETER | 26 | The direction of the bytes in the read (uint)<br>0 = kMSB_IN_LOWEST_ADDRESS_DATA_DIRECTION<br>1 = kLSB_IN_LOWEST_ADDRESS_DATA_DIRECTION |
| kDEVICE_INDIRECT_READ_DATA_SIZE_PER_REGISTER_PARAMETER | 27 | The size of the data per register read in bits (uint) |
| kDEVICE_INDIRECT_READ_CONTROL_REGISTER_PARAMETER | 28 | The read data control register (uint) |
| kDEVICE_INDIRECT_READ_COMMAND_PARAMETER | 29 | The read data command (uint) |
| kDEVICE_INDIRECT_READ_STATUS_REGISTER_PARAMETER | 30 | The read data status register (uint) |
| kDEVICE_INDIRECT_READ_STATUS_MASK_PARAMETER | 31 | The read data status mask (uint) |
| kDEVICE_INDIRECT_READ_STATUS_PARAMETER | 32 | The read data status (uint) |
| kDEVICE_INDIRECT_WRITE_ADDRESS_REGISTER_PARAMETER | 33 | The indirect write address (uint) |
| kDEVICE_INDIRECT_WRITE_ADDRESS_MASK_PARAMETER | 34 | The write address mask (uint) |
| kDEVICE_INDIRECT_WRITE_DATA_REGISTER_PARAMETER | 35 | The write data register (uint) |
| kDEVICE_INDIRECT_WRITE_DATA_DIRECTION_PARAMETER | 36 | The direction of the bytes in the write (uint)<br>0 = kMSB_IN_LOWEST_ADDRESS_DATA_DIRECTION<br>1 = kLSB_IN_LOWEST_ADDRESS_DATA_DIRECTION  |
| kDEVICE_INDIRECT_WRITE_DATA_SIZE_PER_REGISTER_PARAMETER | 37 | The size of the data per register written in bits (uint) |
| kDEVICE_INDIRECT_WRITE_CONTROL_REGISTER_PARAMETER | 38 | The write data control register (uint) |
| kDEVICE_INDIRECT_WRITE_COMMAND_PARAMETER | 39 | The write data command (uint) |
| kDEVICE_INDIRECT_WRITE_STATUS_REGISTER_PARAMETER | 40 | The write data status register (uint) |
| kDEVICE_INDIRECT_WRITE_STATUS_MASK_PARAMETER | 41 | The write data status mask (uint) |
| kDEVICE_INDIRECT_WRITE_STATUS_PARAMETER | 42 | The write data status (uint) |
| kDEVICE_INDIRECT_MEMORY_WIDTH_PARAMETER | 43 | Width of the indirect memory to be read or written (uint) |
| kDEVICE_INDIRECT_MEMORY_MASK_PARAMETER | 44 | Mask used when verifying a write to an indirect memory location (uint) |
| kDEVICE_DIRECT_MEMORY_WIDTH_PARAMETER | 45 | Width of a data register to be directly read or written (uint) |
| kDEVICE_DIRECT_MEMORY_MASK_PARAMETER | 46 | Mask used when verifying a write to a direct memory location (uint) |
| kDEVICE_DIRECT_MEMORY_ACCESS_ADDRESS_TYPE_PARAMETER | 47 | What the increment is when addressing the data registers of the direct memory (uint)<br>0 = kREGISTER_DIRECT_MEMORY_ACCESS_ADDRESS_TYPE (register addressed)<br>1 = kBYTE_DIRECT_MEMORY_ACCESS_ADDRESS_TYPE (byte addressed)<br>2 = kWORD_DIRECT_MEMORY_ACCESS_ADDRESS_TYPE (word addressed) |
| kDEVICE_INPUT_PARAMETER | 48 | Where the device input (Analog, PWM, SENT) is received (uint)<br>0 = None<br>1 = Icc<br>2 = VOut<br>32-63 = Analog Input<br>64-96 = Digital Input |
| kDEVICE_OUTPUT_PARAMETER | 49 | Where the device output (Analog, PWM, SENT) is transmitted (uint)<br>0 = None<br>1 = Vcc<br>2 = Vout<br>32-63 = Analog Output<br>64-96 = Digital Output |
| KDEVICE_DISABLE_EEPROM_WRITES_PARAMETER | 100 | When true, disable the EEPROM writes (uint) |

#### Manchester Parameter Values
| Name | Value | Description
| ---- | ----- | ----------- |
| kMANCHESTER_SYNC_SIZE_PARAMETER | 2000 | Size of the initial sync in commands or replies in bits (uint) |
| kMANCHESTER_COMMAND_SIZE_PARAMETER | 2001 | Size of the command in a read or write command in bits (uint) |
| kMANCHESTER_ID_SIZE_PARAMETER | 2002 | Size of the ID in a read or write command in bits (uint) |
| kMANCHESTER_FIELD_SELECT_SIZE_PARAMETER | 2003 | Size of the field select in a read or write command in bits (uint) |
| kMANCHESTER_ADDRESS_SIZE_PARAMETER | 2004 | Size of the address in a read or write command in bits (uint) |
| kMANCHESTER_READ_DATA_SIZE_PARAMETER | 2005 | Size of the read data in a read response in bits (uint) |
| kMANCHESTER_WRITE_DATA_SIZE_PARAMETER | 2006 | Size of the write data in a write command in bits (uint) |
| kMANCHESTER_STATUS_SIZE_PARAMETER | 2007 | Size of the status in a read response in bits (uint) |
| kMANCHESTER_CRC_SIZE_PARAMETER | 2008 | Size of the CRC in commands or replies in bits (uint) |
| kMANCHESTER_COMMAND_OUTPUT_PARAMETER | 2009 | Where the Manchester command is applied (uint)<br>0 = kNO_MANCHESTER_COMMAND_OUTPUT<br>1 = kVCC_MANCHESTER_COMMAND_OUTPUT<br>2 = kVOUT_MANCHESTER_COMMAND_OUTPUT<br>3 = kGPIO_MANCHESTER_COMMAND_OUTPUT |
| kMANCHESTER_RESPONSE_INPUT_PARAMETER | 2010 | Where the Manchester input is received (uint)<br>0 = kNO_MANCHESTER_RESPONSE_INPUT<br>1 = kVCC_MANCHESTER_RESPONSE_INPUT<br>2 = kVOUT_MANCHESTER_RESPONSE_INPUT<br>3 = kGPIO_MANCHESTER_RESPONSE_INPUT |
| kMANCHESTER_COMMAND_ENABLE_TYPE_PARAMETER | 2011 | Which method is needed for enabling communication with the device (uint)<br>0 = kNO_MANCHESTER_COMMAND_ENABLE<br>1 = kVCC_OVER_VOLTAGE_MANCHESTER_COMMAND_ENABLE<br>2 = kOVERDRIVE_MANCHESTER_COMMAND_ENABLE<br>3 = kPWM_FUNCTION_PULSE_MANCHESTER_COMMAND_ENABLE<br>4 = kSENT_FUNCTION_PULSE_MANCHESTER_COMMAND_ENABLE<br>5 = kTRIGGER_SENT_MANCHESTER_COMMAND_ENABLE<br>6 = kSTOMP_PULSE_MANCHESTER_COMMAND_ENABLE<br>7 = kGPIO_MANCHESTER_COMMAND_ENABLE |
| kMANCHESTER_COMMAND_DRIVER_TYPE_PARAMETER | 2012 | If the hardware supports it, which driver to use for VOut (uint)<br>0 = kOPEN_DRAIN_COMMAND_DRIVER_TYPE<br>1 = kPUSH_PULL_COMMAND_DRIVER_TYPE |
| kMANCHESTER_DELAY_AFTER_COMMAND_ENABLE_PARAMETER | 2013 | Delay before first command after raising Vcc to command enable voltage in seconds (float) |
| kMANCHESTER_COMMAND_ENABLE_VCC_VOLTAGE_PARAMETER | 2014 | Voltage to raise Vcc to when performing command enable (float) |
| kMANCHESTER_COMMAND_ENABLE_VOUT_LEVEL_PARAMETER | 2015 | Logical State to raise VOut to when performing command enable (bool) |
| kMANCHESTER_HANDLES_MULTIPLE_COMMANDS_PARAMETER | 2016 | Set to true if multiple commands can be sent without cycling program enable (bool) |
| kMANCHESTER_HAS_WRITE_RESPONSE_PARAMETER | 2017 | True if the device has a write response. Only useful for EEPROM writes (bool) |
| kMANCHESTER_WRITE_RESPONSE_TRANSITION_PARAMETER | 2018 | Logical State the output transitions to for the write response 0 = high -> low, 1 = low -> high (bool) |
| kMANCHESTER_BIT_RATE_PARAMETER | 2019 | Bit rate in bits per second (uint) |
| kMANCHESTER_HIGH_LEVEL_VOLTAGE_PARAMETER | 2020 | Manchester high voltage (float) |
| kMANCHESTER_LOW_LEVEL_VOLTAGE_PARAMETER | 2021 | Manchester low voltage (float) |
| kMANCHESTER_TRIGGER_WIDTH_PARAMETER | 2022 | Trigger Width in seconds (float) |
| kMANCHESTER_TRIGGER_DELAY_WIDTH_PARAMETER | 2023 | Delay after Trigger in seconds (float) |
| kMANCHESTER_STOMP_WIDTH_PARAMETER | 2024 | Stomp Width in seconds (float) |
| kMANCHESTER_STOMP_DELAY_WIDTH_PARAMETER | 2025 | Delay after Stomp in seconds (float) |
| kMANCHESTER_LOW_BEFORE_COMMAND_WIDTH_PARAMETER | 2026 | Low before command Width in seconds (float) |
| kMANCHESTER_BIT_TIMES_BEFORE_COMMAND_PARAMETER | 2027 | Number of bit times low before the command (uint) |
| kMANCHESTER_BIT_TIMES_AFTER_COMMAND_PARAMETER | 2028 | Number of bit times low after the command (uint) |
| kMANCHESTER_DELAY_BETWEEN_COMMANDS_PARAMETER | 2029 | Delay in seconds between commands (float) |
| kMANCHESTER_COMMAND_RETRIES_PARAMETER | 2030 | Number of Command Retries. Commands are retried if reads fail or writes do not get a write response (uint) |
| kMANCHESTER_COMMUNICATION_ENABLE_FLAG_PARAMETER | 2031 | The GPIO bit that is set to an active state when communication is desired with the device. 0-31 (uint) |
| kMANCHESTER_COMMUNICATION_ENABLE_FLAG_ACTIVE_STATE_PARAMETER | 2032 | The active state of the GPIO bit when communication is desired with the device. (bool) |
| kMANCHESTER_ID_PARAMETER | 2100 | Manchester ID (uint) |
| kMANCHESTER_FIELD_SELECT_PARAMETER | 2101 | Field select value (uint) |
| kMANCHESTER_HOLD_COMMUNICATION_ENABLE_PARAMETER | 2203 | Manchester hold communication enable (bool) |

#### SENT Parameter Values
| Name | Value | Description |
| ---- | ----- | ----------- |
| kSENT_NUMBER_OF_NIBBLES_PARAMETER | 4000 | Number of nibbles in sent message (uint) |
| kSENT_TICK_TIME_PARAMETER | 4001 | Tick time in seconds (float) |
| kSENT_INCLUDE_SCN_IN_CRC_PARAMETER | 4002 | Include the status and control nibble in the CRC (bool) |
| kSENT_TYPE_PARAMETER | 4003 | Type of SENT (uint)<br>0 = kSENT_STREAMING_TYPE<br>1 = kSENT_TRIGGERED_TYPE<br>2 = kSENT_ADDRESSABLE_TYPE<br>3 = kSENT_SEQUENTIAL_TYPE |
| kSENT_MAX_SENSOR_ID_PARAMETER | 4004 | Maximum sensor id (uint) |
| kSENT_TRIGGER_WIDTH_PARAMETER | 4005 | TSENT Trigger Width in ticks (uint) |
| kSENT_AUX_PULSE_WIDTH_PARAMETER | 4006 | ASENT and SSENT F_AUX Pulse Width in ticks (uint) |
| kSENT_ADDRESS_PULSE_WIDTH_PARAMETER | 4007 | ASENT IncAdr Pulse Width in ticks and does not include the 5 tick low period (uint) |
| kSENT_SLOW_SERIAL_DATA_MODE_PARAMETER | 4008 | The slow serial data mode (uint)<br>0 = kSENT_STANDARD_SLOW_SERIAL_DATA_MODE<br>1 = kSENT_EXTENDED_SLOW_SERIAL_DATA_MODE |
| kSENT_SYNC_PULSE_WIDTH_PARAMETER | 4009 | SSENT F_SYNC Pulse Width in ticks (uint) |
| kSENT_OUTPUT_PULSE_WIDTH_PARAMETER | 4010 | ASENT and SSENT F_OUTPUT Pulse Width in ticks (uint) |
| kSENT_SAMPLE_PULSE_WIDTH_PARAMETER | 4011 | ASENT and SSENT F_SAMPLE Pulse Width in ticks (uint) |
| kSENT_SENSOR_ID_PARAMETER | 4100 | Sensor id (uint) |

## Device Memory Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Read](#Read) | 2030 | Read memory locations from the device |
| [Read Field](#Read-Field) | 2031 | Read memory fields from the device |
| [Write](#Write) | 2032 | Write memory locations to the device |
| [Write Field](#Write-Field) | 2033 | Write memory fields to the device |
| [Write then Verify Write](#Write-And-Verify) | 2034 | Write memory locations to the device and then verify what was written |
| [Write Field then Verify Write](#Write-Field-And-Verify) | 2035 | Write memory fields to the device and then verify what was written |

### Device Memory Addresses
These commands are high level commands performing reads and writes of the memory of a device. In order for these commands to succeed, the protocol must be set and the protocol parameters must match what the device is expecting.
A memory address is a 32-bit unsigned number where the lower 24 bits are the address and the upper 8 bits are flags which describe the access. The flags are described in the table below.
|Bit Name|Bit Number(s)|Description|
|-|-|-|
|WriteOnly|31|When true, the memory location is write only, it does not respond to a read so a 0 is returned.|
|MemorySpace|30|0 = direct memory access<br>1 = indirect memory access|
|WriteMode|29|0 = default write mode<br>1 = don’t increment address between writes|
|Reserved|28:24|Currently unused but reserved for future purposes|

Possible errors in all the replys are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has, kCOMMUNICATION_PROTOCOL_NOT_SET_ERROR if the communication protocol is not set, kBAD_COMMUNICATION_PROTOCOL_ERROR if the protocol is not one where the read or write device memory is supported, kUNITIALIZED_ERROR if a required device memory parameter is not set.
In order for the read and write memory commands to correctly execute, a number of memory parameters need to be set. kDEVICE_DIRECT_MEMORY_WIDTH_PARAMETER sets the size of a direct memory read or write. When a device has only direct memory then kDEVICE_HAS_INDIRECT_MEMORY_PARAMETER needs to be set to false otherwise it needs to be set to true. If there is an indirect memory then the following parameters need to be set: kDEVICE_INDIRECT_MEMORY_WIDTH_PARAMETER,
kDEVICE_INDIRECT_READ_ADDRESS_REGISTER_PARAMETER,
kDEVICE_INDIRECT_READ_ADDRESS_MASK_PARAMETER,
kDEVICE_INDIRECT_READ_DATA_REGISTER_PARAMETER,
kDEVICE_INDIRECT_READ_DATA_DIRECTION_PARAMETER,
kDEVICE_INDIRECT_READ_DATA_SIZE_PER_REGISTER_PARAMETER,
kDEVICE_INDIRECT_READ_CONTROL_REGISTER_PARAMETER,
kDEVICE_INDIRECT_READ_COMMAND_PARAMETER,
kDEVICE_INDIRECT_READ_STATUS_REGISTER_PARAMETER,
kDEVICE_INDIRECT_READ_STATUS_MASK_PARAMETER,
kDEVICE_INDIRECT_READ_STATUS_PARAMETER,
kDEVICE_INDIRECT_WRITE_ADDRESS_REGISTER_PARAMETER,
kDEVICE_INDIRECT_WRITE_ADDRESS_MASK_PARAMETER,
kDEVICE_INDIRECT_WRITE_DATA_REGISTER_PARAMETER,
kDEVICE_INDIRECT_WRITE_DATA_DIRECTION_PARAMETER,
kDEVICE_INDIRECT_WRITE_DATA_SIZE_PER_REGISTER_PARAMETER,
kDEVICE_INDIRECT_WRITE_CONTROL_REGISTER_PARAMETER,
kDEVICE_INDIRECT_WRITE_COMMAND_PARAMETER,
kDEVICE_INDIRECT_WRITE_STATUS_REGISTER_PARAMETER,
kDEVICE_INDIRECT_WRITE_STATUS_MASK_PARAMETER,
kDEVICE_INDIRECT_WRITE_STATUS_PARAMETER,
kDEVICE_INDIRECT_MEMORY_WIDTH_PARAMETER,
kDEVICE_INDIRECT_MEMORY_MASK_PARAMETER.

### Read Device Memory

Read the list of device memory addresses.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(4*count))|
|2|command_id|uint|2|Command id (2030)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to read|
|8|addresses|uint|4* count|Addresses to read|

Possible errors in the reply are kCRC_ERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREAD_TIMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_READ_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read and kREAD_ERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(8*count))|
|2|command_id|uint|2|Command id that is being replied to (2030)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were read|
|8|item|struct|8 * count|Read response for each address|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|error|int|2|The error response of the read from that address|
|2|status|uint|2|The status of the read from that address|
|4|value|uint|4|Value read from the address|

### Read Device Field

Read the list of device fields. If multiple fields are at the same memory address, then only one memory read should be done for those fields.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(8*count))|
|2|command_id|uint|2|Command id (2031)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to read|
|8|item|struct|8 * count|Field addresses to read|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to read|
|4|high_bit|uint|2|Most significant bit of the field|
|6|low_bit|uint|2|Least significant bit of the field|

Possible errors in the reply are kCRC_ERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREAD_TIMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_READ_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read and kREAD_ERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(8 * count))|
|2|command_id|uint|2|Command id that is being replied to (2031)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were read|
|8|item|struct|8 * count|Read response for each address|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|error|int|2|The error response of the read from that address|
|2|error|int|2|The status response of the read from that address|
|4|value|uint|4|Value read from the field right justified|

### Write Device Memory

Write the list of values to the device memory addresses.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(8*count))|
|2|command_id|uint|2|Command id (2032)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to write|
|8|item|struct|8* count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written|

Possible errors in the reply are kEEPROM_WRITE_DISABLED_ERROR if EEPROM write are disabled , kWRITET_IMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_WRITE_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kWRITE_ERROR when the write fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (2032)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

### Write Device Field

Read the memory addresses from the device, fill in the field values then write the address back to the device.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(12*count))|
|2|command_id|uint|2|Command id (2033)|
|6|device_id|uint|2|Which device to perform command on|
|8|count|uint|2|Number of addresses to write|
|10|item|struct|12*count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written (right justified)|
|8|high_bit|uint|2|Most significant bit of the field|
|10|low_bit|uint|2|Least significant bit of the field|

Possible errors in the reply are kCRCERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kEEPROM_WRITE_DISABLED_ERROR if EEPROM write are disabled, kREAD_TIMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_READ_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kREAD_ERROR when the read fails. Other possible errors in the reply are kWRITE_TIMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_WRITET_IMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kWRITE_ERROR when the write fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (2033)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

### Write Device Memory and Verify

Write the list of values to the device memory addresses then read them back and verify that the writes were performed correctly. When verifying direct memory locations, use the parameter kDEVICE_DIRECT_MEMORY_MASK_PARAMETER to mask out the ECC bits and for indirect memory use the parameter kDEVICE_INDIRECT_MEMORY_MASK_PARAMETER.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(8*count))|
|2|command_id|uint|2|Command id (2034)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to write|
|8|item|struct|8*count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written|

Possible errors in the reply are kWRITE_NOT_VERIFIED_ERROR if the memory read does not match what was written, kEEPROM_WRITE_DISABLED_ERROR if EEPROM write are disabled, kWRITE_TIMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_WRITE_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kWRITE_ERROR when the write fails. Other possible errors in the reply are kCRC_ERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREAD_TIMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_READ_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kREAD_ERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (2034)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

### Write Device Field and Verify

Read the memory addresses from the device, fill in the field values then write the address back to the device then read the memory address back from the device and verify that the field values were correctly written.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8+(12*count))|
|2|command_id|uint|2|Command id (2035)|
|4|device_id|uint|2|Which device to perform command on|
|6|count|uint|2|Number of addresses to write|
|8|item|struct|12*count|Addresses and values to write|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|address|uint|4|Address to be written|
|4|value|uint|4|Value to be written (right justified)|
|8|high_bit|uint|2|Most significant bit of the field|
|10|low_bit|uint|2|Least significant bit of the field|

Possible errors in the reply are kWRITE_NOT_VERIFIED_ERROR if the memory read does not match what was written, kEEPROM_WRITE_DISABLED_ERROR if EEPROM write are disabled, kWRITE_TIMEOUT_ERROR if the device did not respond in a timely manner, kINDIRECT_WRITE_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect write and kWRITE_ERROR when the write fails. Other possible errors in the reply are kCRC_ERROR  if the protocol has a CRC and the reply from the device fails the CRC check, kREADTIMEOUTERROR if the device did not respond in a timely manner, kINDIRECT_READ_TIMEOUT_ERROR if the address is an indirect address and the device did not respond in a timely manner to the indirect read, kREAD_ERROR when the read fails.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+(2*count))|
|2|command_id|uint|2|Command id that is being replied to (2035)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|Number of addresses that were written|
|8|errors|int|2*count|Write response for each address|

## Device Output Commands

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Read Device Output Voltage](#Read-Device-Output-Voltage) | 1040 | Read VOut voltage |
| [Read Device Output Digital](#Read-Device-Output-Digital) | 1041 | Read digital value from the device |
| [Read Device Output PWM](#Read-Device-Output-PWM) | 1042 | Read PWM from the device |
| [Read Device Output SENT](#Read-Device-Output-SENT) | 1043 | Read SENT value from the device |
| [Read Device Output SENT Slow Serial Data](#Read-Device-Output-SENT-Slow-Serial-Data) | 1044 | Read the SENT Slow Serial Data from the device |

The device output commands will read from the device and return the read value.
Possible errors in all of the replys are kINVALID_DEVICE_ERROR when the device is not one in the device table this programmer has.

### Read Device Output Voltage
Read the voltage on device input.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2040)|
|4|device_id|uint|2|Which device to perform command on|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (2040)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|float|4|Voltage read|

### Read Device Output Digital
Perform a memory read of the device digital output address.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2041)|
|4|device_id|uint|2|Which device to perform command on|

Errors are the same as the Read memory command.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (2041)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|int|4|Digital Data read|

### Read Device Output PWM
Read the duty cycle and frequency on VOut.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2042)|
|4|device_id|uint|2|Which device to perform command on|

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (16)|
|2|command_id|uint|2|Command id that is being replied to (2042)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|duty_cycle|float|4|Duty Cycle read|
|12|frequency|float|4|Frequency of the duty cycle|

### Read Device Output SENT
Read a SENT message on VOut. If the SENT mode is TSENT or SSENT, then send the trigger then read the SENT message, if the SENT mode is ASENT then send the addressing pulse and read the SENT message.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2043)|
|4|device_id|uint|2|Which device to perform command on|

Possible errors are kCRC_ERROR if the SENT message fails the CRC check, kTIMEOUT_ERROR if the SENT message is not received in a timely manner.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (2043)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|SENT message read|

### Read Device Output SENT Slow Serial Data
Read a SENT slow serial data on VOut. If the SENT mode is TSENT or SSENT, then send the trigger then read the SENT message, if the SENT mode is ASENT then send the addressing pulse and read the SENT message. The slow serial data is contained in a number of SENT messages, so the required number of messages are read to construct the slow serial data.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (2044)|
|4|device_id|uint|2|Which device to perform command on|

Possible errors are kCRC_ERROR if one of the SENT message fails the CRC check, kTIMEOUT_ERROR if one of the SENT messages is not received in a timely manner.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (2044)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|SENT Slow Serial Data read|
