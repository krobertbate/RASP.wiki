These commands operate on ports. A port is a grouping of resources.

| Name | Command ID | Description |
| ---- | ---------- | ----------- |
| [Set VCC](#Set-Vcc) | 100 | Set the Vcc on the port to the desired voltage. Also send access codes to devices if desired |
| [Get VCC](#Get-Vcc) | 101 | Get the voltage on the port |
| [Get ICC](#Get-Icc) | 102 | Get the current being supplied by the port |
| [Set Port Feature](#Set-Port-Feature) | 103 | Set the value of a feature for the port |
| [Get Port Feature](#Get-Port-Feature) | 104 | Get the value of a feature of the port |
| [Set Port Float Feature](#Set-Port-Float-Feature) | 105 | Set the floating-point value of a feature for the port |
| [Get Port Float Feature](#Get-Port-Float-Feature) | 106 | Get the floating-point value of a feature of the port |
| [Get Port Feature Characteristics](#Get-Port-Feature-Characteristics) | 107 | Get the characteristics of a feature of the port |
| [Get Port Float Feature Characteristics](#Get-Port-Float-Feature-Characteristics) | 108 | Get the characteristics of a floating-point feature of the port |
| [Get Port Errors](#Get-Port-Errors) | 109 | Return all of the currently latched errors for the port |
| [Reset Port Errors](#Reset-Port-Errors) | 110 | Reset all of the latched errors of the port |

## Set Vcc
The set Vcc command will set the Vcc for the desired port to the desired voltage. If the unlock field is not 0 then any device which is on the desired port and requires or requests an unlock access code at power up is sent it’s unlock access code. If a hardware error affects the Vcc of the port then the kVCCHARDWAREERROR will be returned.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (100)|
|4|port|uint|2|Which port to perform command on|
|6|unlock|bool|2|If not 0, send unlock codes to all devices connected to this port|
|8|voltage|float|4|Voltage to set Vcc to|

Possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has,  kOUTOFRANGEERROR if the voltage is less than 0 or exceeds the capability of Vcc and kOVERCURRENTERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (100)|
|4|error|int|2|The error response of the command|

## Get Vcc
The get Vcc command will return the voltage that is outputing.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (101)|
|4|port|uint|2|Which port to perform command on|

The possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has and kOVERCURRENTERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (101)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|voltage|float|4|Voltage read from port (in volts)|

## Get Icc
The get Icc command will return the current that is outputing.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (102)|
|4|port|uint|2|Which port to perform command on|

The possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has and kOVERCURRENTERROR.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (102)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|current|float|4|Current read from port (in amps)|

## Set Port Feature
The set feature command will set the feature on the desired port to the desired value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (103)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to set|
|10|value|uint|4|New feature value|

The possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has, kUNKNOWNPARAMETERERROR for an unknown feature and kBADPARAMETERVALUEERROR for a value which is not valid for the requested feature or kOUTOFRANGEERROR for features that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (103)|
|4|error|int|2|The error response of the command|

## Get Port Feature
The get feature command will return the current feature value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (104)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

The possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has, kUNKNOWNPARAMETERERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (104)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|uint|4|The feature value|

## Set Port Float Feature
The set float feature command will set the feature on the desired port to the desired value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (12)|
|2|command_id|uint|2|Command id (105)|
|4|port|uint|2|Which port to feature command on|
|6|feature|uint|2|Which feature to set|
|8|value|float|4|New feature value|

The possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has, kUNKNOWNPARAMETERERROR for an unknown feature and kBADPARAMETERVALUEERROR for a value which is not valid for the requested feature or kOUTOFRANGEERROR for features that have ranges of values.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (105)|
|4|error|int|2|The error response of the command|

## Get Port Float Feature
The get float feature command will return the current feature value.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (106)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

The possible errors in the reply are kINVALIDPORTERROR when the port is not one this programmer has, kUNKNOWNPARAMETERERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12)|
|2|command_id|uint|2|Command id that is being replied to (106)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|value|float|4|The feature value|

## Get Port Feature Characteristics
The get feature characteristics command will return the current feature characteristics.
- Type will be 1 = range, 2 = enumeration, 3 = bit enumeration. 
- Count is the number of values in the values array. If the type is 1 (range) then there will be 2 values.
- Values are an array of values.
- Value_names is a string where each value can have a name that is separated by ‘;’.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (107)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

A possible error in the reply is kUNKNOWNPARAMETERERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12 + 4*count + length)|
|2|command_id|uint|2|Command id that is being replied to (107)|
|4|error|int|2|The error response of the command|
|6|unused|uint|2|Unused|
|8|type|uint|2|The feature characteristics type|
|10|count|uint|2|The number of entries|
|12|values|uint|4*count|The possible values or the range of values depending on the type|
|12+4*count|value_names|char|length of string|The names of the values separated by a ‘;’|

## Get Port Float Feature Characteristics
The get feature characteristics command will return the current feature value.
- Type will be 1 = range, 2 = enumeration, 3 = bit enumeration. 
- Count is the number of values in the values array. If the type is 1 (range) then there will be 2 values.
- Values are an array of values.
- Value_names is a string where each value can have a name that is separated by ‘;’.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (8)|
|2|command_id|uint|2|Command id (108)|
|4|port|uint|2|Which port to perform command on|
|6|feature|uint|2|Which feature to get|

A possible error in the reply is kUNKNOWNPARAMETERERROR for an unknown feature.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (12 + 4*count + length)|
|2|command_id|uint|2|Command id that is being replied to (108)|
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
|PortVoutPullupSelection | 0 | Which pull-up is used on Vout (uint) <br /> 0 = off <br /> > 0 = hardware specific|
|PortVoutPulldownSelection | 1 | Which pulldown is used on Vout (uint) <br /> 0 = off <br /> > 0 = hardware specific|
|PortVoutPullupVoltage | 2 | What voltage is used on the Vout pull-up (float)|
|PortInputThreshold | 3 | The input threshold voltage (float)|
|PortInputHysteresis | 4 | The input hysteresis voltage (float)|
|PortGPIOEnable | 5 | Enable Port GPIOs.  When disabled, the lines are High-Z. (bool)|
|PortGPIOPullupSelection | 6 | Which pull-up is used on the Port GPIO bus (uint)<br /> 0 = off<br /> > 0 = hardware specific<br /> Only when Port GPIOs are enabled.|
|PortGPIOVoltage | 7 | GPIO voltage (float)|
|PortI2CEnable | 8 | Enable Port I2C bus. When disabled, the lines are High-Z except if the lines are also Port GPIOs then they are switched to Port GPIO control. (bool)
|PortI2CPullupSelection | 9 | Which pull-up is used on the Port I2C bus (uint) <br /> 0 = off <br /> > 0 = hardware specific <br /> Only when Port I2C is enabled.|
|PortI2CVoltage | 10 | Port I2C Bus voltage (float)|
|PortSPIEnable | 11 | Enable Port SPI bus. When disabled, the lines are High-Z except if the lines are also Port GPIOs then they are switched to Port GPIO control. (bool)|
|PortSPIVoltage | 12 | SPI Bus voltage (float)|
|PortVccRisingSlewRate  | 13 | Slew rate in volts per microseconds for the rising Vcc (float)|
|PortVccFallingSlewRate  | 14 | Slew rate in volts per microseconds for the falling Vcc (float)|
|PortVccOverCurrentLimitEnable | 15 | Enable Port Overcurrent limit for Vcc (bool)|
|PortVccOverCurrentLimit | 16 | Port Overcurrent limit for Vcc in Amps (float)|
|PortVoutOverCurrentLimitEnable | 17 | Enable Port Overcurrent limit for Vout (bool)|
|PortVoutOverCurrentLimit | 18 | Port Overcurrent limit for Vout in Amps (float)|

## Get Port Errors
The get errors command will return all the currently latched errors for the port.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (109)|
|4|port|uint|2|Which port to perform command on|

A possible error in the reply is kINVALIDPORTERROR  for an unknown port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (8 + 2*count)|
|2|command_id|uint|2|Command id that is being replied to (109)|
|4|error|int|2|The error response of the command|
|6|count|uint|2|The number of errors|
|8|errors|uint|2*count|The array of errors|

## Reset Port Errors
The reset errors command will reset all the currently latched errors. If the condition that is causing the error is still in effect, the error will be relatched.

|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|command_size|uint|2|Size of the command including the command size word (6)|
|2|command_id|uint|2|Command id (110)|
|4|port|uint|2|Which port to perform command on|

A possible error in the reply is kINVALIDPORTERROR  for an unknown port.
|Offset (decimal)|Field|Type|Size (bytes)|Description|
|-|-|-|-|-|
|0|reply_size|uint|2|Size of the reply including the reply size word (6)|
|2|command_id|uint|2|Command id that is being replied to (110)|
|4|error|int|2|The error response of the command|
