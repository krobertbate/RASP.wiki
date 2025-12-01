These commands operate on ports. A port is a grouping of resources.

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Set Port VCC](#Set-Port-Vcc) | 1000 | Set the Vcc on the port to the desired voltage. Also send access codes to devices if desired |
| [Get Port VCC](#Get-Port-Vcc) | 1001 | Get the voltage on the port |
| [Get Port ICC](#Get-Port-Icc) | 1002 | Get the current being supplied by the port |
| [Get Port Errors](#Get-Port-Errors) | 1003 | Return all of the currently latched errors for the port |
| [Reset Port Errors](#Reset-Port-Errors) | 1004 | Reset all of the latched errors of the port |
| [Set Port Feature](#Set-Port-Feature) | 1010 | Set the value of a feature for the port |
| [Get Port Feature](#Get-Port-Feature) | 1011 | Get the value of a feature of the port |
| [Get Port Feature Characteristics](#Get-Port-Feature-Characteristics) | 1012 | Get the characteristics of a feature of the port |
| [Set Port Float Feature](#Set-Port-Float-Feature) | 1013 | Set the floating-point value of a feature for the port |
| [Get Port Float Feature](#Get-Port-Float-Feature) | 1014 | Get the floating-point value of a feature of the port |
| [Get Port Float Feature Characteristics](#Get-Port-Float-Feature-Characteristics) | 1015 | Get the characteristics of a floating-point feature of the port |
| [Create Device](#Create-Device) | 1020 | Create a device that is connected to the port |
| [Get Port Devices](#Get-Port-Devices) | 1021 | Get the devices currently connected to this port |

## Set Port Vcc
The set port Vcc command will set the Vcc for the desired port to the desired voltage. If the unlock field is not 0 then any device which is on the desired port and requires or requests an unlock access code at power up is sent it’s unlock access code. If a hardware error affects the Vcc of the port then the kCOMMAND_FAILED_ERROR will be returned.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (1000)|
|4|port|uint|2|Which port to perform command on|
|6|unlock|bool|2|If not 0, send unlock codes to all devices connected to this port|
|8|voltage|float|4|Voltage to set Vcc to|

Possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kOUT_OF_RANGE_ERROR if the voltage is less than 0 or exceeds the capability of Vcc and kOVER_CURRENT_VCC_ERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1000)|
|4|error|int|2|The error response of the command|

## Get Port Vcc
The get port Vcc command will return the voltage that is outputting.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1001)|
|4|port|uint|2|Which port to perform command on|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has and kOVER_CURRENT_VCC_ERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1001)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|voltage|float|4|Voltage read from port (in volts)|

## Get Port Icc
The get port Icc command will return the current that is outputting.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1002)|
|4|port|uint|2|Which port to perform command on|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has and kOVER_CURRENT_VCC_ERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1002)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|current|float|4|Current read from port (in amps)|

## Get Port Errors
The get errors command will return all the currently latched errors for the port.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1003)|
|4|port|uint|2|Which port to perform command on|

A possible error in the reply is kINVALID_PORT_ERROR for an unknown port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8 + 2*count)|
|2|command_id|uint|2|Command id that is being replied to (1003)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|The number of errors|
|8|errors|int|2*count|The array of errors|

## Reset Port Errors
The reset errors command will reset all the currently latched errors. If the condition that is causing the error is still in effect, the error will be relatched.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1004)|
|4|port|uint|2|Which port to perform command on|

A possible error in the reply is kINVALID_PORT_ERROR  for an unknown port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1004)|
|4|error|int|2|The error response of the command|

## Set Port Feature
The set port feature command will set the feature on the desired port to the desired value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (1010)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to set|
|10|value|uint|4|New feature value|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kUNKNOWN_FEATURE_ERROR for an unknown feature and kBAD_FEATURE_VALUE_ERROR for a value which is not valid for the requested feature or kFEATURE_VALUE_OUT_OF_RANGE_ERROR for features that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1010)|
|4|error|int|2|The error response of the command|

## Get Port Feature
The get port feature command will return the current feature value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1011)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kUNKNOWN_FEATURE_ERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (1011)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|The feature value|

## Get Port Feature Characteristics
The get port feature characteristics command will return the current feature characteristics.
- Type will be 1 = range, 2 = enumeration, 3 = bit enumeration. 
- Count is the number of values in the values array. If the type is 1 (range) then there will be 2 values.
- Values are an array of values.
- Value_names is a string where each value can have a name that is separated by ‘;’.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1012)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kUNKNOWN_FEATURE_ERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12 + 4*count + length)|
|2|command_id|uint|2|Command id that is being replied to (1012)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|type|uint|2|The feature characteristics type|
|10|count|uint|2|The number of entries|
|12|values|uint|4*count|The possible values or the range of values depending on the type|
|12+4*count|value_names|char|length of string|The names of the values separated by a ‘;’|

## Set Port Float Feature
The set port float feature command will set the feature on the desired port to the desired value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (1013)|
|4|port|uint|2|Which port to feature command on|
|6|feature|uint|2|Which feature to set|
|8|value|float|4|New feature value|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kUNKNOWN_FEATURE_ERROR for an unknown feature and kBAD_FEATURE_VALUE_ERROR for a value which is not valid for the requested feature or kFEATURE_VALUE_OUT_OF_RANGE_ERROR for features that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (1013)|
|4|error|int|2|The error response of the command|

## Get Port Float Feature
The get port float feature command will return the current feature value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (114)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kUNKNOWN_FEATURE_ERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (114)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|float|4|The feature value|

## Get Port Float Feature Characteristics
The get feature characteristics command will return the current feature value.
- Type will be 1 = range, 2 = enumeration, 3 = bit enumeration. 
- Count is the number of values in the values array. If the type is 1 (range) then there will be 2 values.
- Values are an array of values.
- Value_names is a string where each value can have a name that is separated by ‘;’.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (1015)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

The possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kUNKNOWN_FEATURE_ERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12 + 4*count + length)|
|2|command_id|uint|2|Command id that is being replied to (1015)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|type|uint|2|The feature characteristics type|
|10|count|uint|2|The number of entries|
|12|values|float|4*count|The possible values or the range of values depending on the type|
|12 + 4 * count|value_names|char|length of string|The names of the values separated by a ‘;’|

## Port Feature Values
Port features control the port hardware and when they are set, change the port hardware immediately. Not all features will be available on all ports.
| Name | Feature ID | Description|
|-|-|-|
|kPORT_VOUT_PULLUP_SELECTION_FEATURE | 1 | Which pull-up is used on Vout (uint) <br> 0 = off <br> > 0 = hardware specific|
|kPORT_VOUT_PULLDOWN_SELECTION_FEATURE | 2 | Which pulldown is used on Vout (uint) <br> 0 = off <br> > 0 = hardware specific|
|kPORT_VOUT_PULLUP_VOLTAGE_FEATURE | 3 | What voltage is used on the Vout pull-up (float)|
|kPORT_INPUT_THRESHOLD_FEATURE | 4 | The input threshold voltage (float)|
|kPORT_INPUT_HYSTERESIS_FEATURE | 5 | The input hysteresis voltage (float)|
|kPORT_GPIO_ENABLE_FEATURE | 6 | Enable Port GPIOs.  When disabled, the lines are High-Z. (bool)|
|kPORT_GPIO_PULLUP_SELECTION_FEATURE | 7 | Which pull-up is used on the Port GPIO bus (uint)<br> 0 = off<br> > 0 = hardware specific<br> Only when Port GPIOs are enabled.|
|kPORT_GPIO_VOLTAGE_FEATURE | 8 | GPIO voltage (float)|
|kPORT_I2C_ENABLE_FEATURE | 9 | Enable Port I2C bus. When disabled, the lines are High-Z except if the lines are also Port GPIOs then they are switched to Port GPIO control. (bool)
|kPORT_I2C_PULLUP_SELECTION_FEATURE | 10 | Which pull-up is used on the Port I2C bus (uint) <br> 0 = off <br> > 0 = hardware specific <br> Only when Port I2C is enabled.|
|kPORT_I2C_VOLTAGE_FEATURE | 11 | Port I2C Bus voltage (float)|
|kPORT_SPI_ENABLE_FEATURE | 12 | Enable Port SPI bus. When disabled, the lines are High-Z except if the lines are also Port GPIOs then they are switched to Port GPIO control. (bool)|
|kPORT_SPI_VOLTAGE_FEATURE | 13 | SPI Bus voltage (float)|
|kPORT_VCC_RISING_SLEW_RATE_FEATURE  | 14 | Slew rate in volts per microseconds for the rising Vcc (float)|
|kPORT_VCC_FALLING_SLEW_RATE_FEATURE  | 15 | Slew rate in volts per microseconds for the falling Vcc (float)|
|kPORT_VCC_OVER_CURRENT_LIMIT_ENABLE_FEATURE | 16 | Enable Port Overcurrent limit for Vcc (bool)|
|kPORT_VCC_OVER_CURRENT_LIMIT_FEATURE | 17 | Port Overcurrent limit for Vcc in Amps (float)|
|kPORT_VOUT_OVER_CURRENT_LIMIT_ENABLE_FEATURE | 18 | Enable Port Overcurrent limit for Vout (bool)|
|kPORT_VOUT_OVER_CURRENT_LIMIT_FEATURE | 19 | Port Overcurrent limit for Vout in Amps (float)|

## Create Device
Create a device and assign it to a port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1020)|
|4|port|uint|2|Which port to perform command on|

Possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has, kTOO_MANY_DEVICES_ERROR if there are already the maximum number of devices on the port or the programmer.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8)|
|2|command_id|uint|2|Command id that is being replied to (1020)|
|4|error|int|2|The error response of the command|
|6|device_id|uint|2|The device id created|

## Get Port Devices
Return an array of device ids that are assigned to this port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (1021)|
|4|port|uint|2|Which port to perform command on|

Possible errors in the reply are kINVALID_PORT_ERROR when the port is not one this programmer has.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8+2*count)|
|2|command_id|uint|2|Command id that is being replied to (1021)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|The number of devices|
|8|device_ids|uint|2*count|The device ids|
