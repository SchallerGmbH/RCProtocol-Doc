# RCP Protocol (Command Interface) 

**Version : 0.1** - ⚠️ 🚧 draft  

**Date : 09.06.2026**

## History 📜

| Version | Notes                         | Date       |
|---------|-------------------------------|------------|
|  0.1    | first release - ⚠️ 🚧 draft  | 09.06.2026 |

## Requirements ⫶☰
- fast 🚀
- efficient 👌
- checksum
- binary format 0️⃣1️⃣0️⃣1️⃣
- supports bluetooth 🛜 wuespp (Proteus III)

## Supported Commands ✅>_
- ✅ get device information
- ✅ switch between old and new protocol
- ✅ get calibration curves
- ✅ selection of calibration curves
- ✅ execute adjust (offset ?)
- ✅ get actual measured values (display)
- ✅ send after action (auto-send / "Online Senden") - replacement for Log
- ✅ get and set date + time (seconds since 1970 : [see unixtimestamp](https://www.unixtimestamp.com))
- ✅ get and set date + time by string (formating as with "&d" command "yy.mm.dd HH:MM:SS")
- ✅ get and set display menu language
- ✅ get battery / accumulator charge condition in 25% steps
- ✅ remote Power Up - works on Uart only
- ✅ remote Power Down - works on Uart only

## Future Commands 🔮>_
- ❌ starting of measurement (i.e. BMA)
- ❌ get last measured values - Logs
- ❌ clear last measured and stored values - Logs
- ❌ clear all measured and stored values - Logs
- ❌ lock / unklock keys for display menu
- ❌ enable / disable auto-send function 
- ❌ framecounter for bigger messages
  
## 1 General

There are four differerent message groups.

- Requeset
    - does request data 
    - or triggers an action (i.e. powerdown, reset ...)

- Conformation
    - instantly feedback, that the request has been recognized

- Indication or response
    - acknowledge for executing the triggered action
    - indication of device triggered event (not implemented now)
    - responding requested data

- Error
    - responding on request with erroneous format or data
    - responding on actions that failed
  
**The message group is stored in the 2 most significant bits in the command byte**  

| Postfix  | value (hex) |  Description                            |
|----------|-------------|-----------------------------------------|
| ..._REQ  |  ```00```   |  Request data  / trigger actions        |
| ..._CNF  |  ```40```   |  Conformation                           |
| ..._IND  |  ```80```   |  Indication / Response data             |
| ..._ERR  |  ```C0```   |  Error                                  |

## 1.1 Abbreviations

| Abbreviation   | Name                       |  Description                               |
|----------------|----------------------------|--------------------------------------------|
| BT             | bluetooth                  |                                            |
| CS             | checksum                   |                                            |
| ZT             | zero termination of string | = HEX ```00``` or ```"\0"```               |
| CR             | carriage return            | = HEX ```0D``` or ```"\r"```               |
| LF             | line feed                  | = HEX ```0A``` or ```"\n"```               |
| TAB            | tabulator                  | = HEX ```09``` or ```"\t"```               |
| EOL            | end of line                | = HEX ```0D 0A``` of ```"\r\n"```          |
| LE             | little endian              |                                            |
| CLI            | command line interface     | classic hmc protocol                       |
| RCP            | remote control protocol    | new hmc protocol described in this doc     |
| RCP_START      | startbyte                  | start/header byte for rcp (allways 0x01)   |
<br>

## 1.2 RCP Structure

| Start signal | Command | Length               | Payload      | Checksum |
|--------------|---------|----------------------|--------------|----------|
|    0x01      | 1 byte  | 2 Bytes (LSB first ) | Length Bytes | 1 Byte   |

- 1 byte start/header byte : RCP_START = 0x01 (to not collide with WESPP)
- 1 byte command (upper 2 bits for message type)
- 2 byte length, 16 bit lsb first
- n bytes payload, variable length - depends on command
- 1 bytes checksum (xor, startvalue=0)

## 1.3 RCP Checksum
For calculating the RCP Checksum XOR all data from RCP_START to last payload byte with startvalue = 0
is calculated (xor, startvalue=0)
- example: 0x01 ^ command ^ length ^ payload = Checksum  
```01 20 02 00 02 07 26``` :  00 ^ 01 ^ 20 ^ 02 ^ 00 ^ 02 ^ 07 = 26

## 1.4 one byte MCU signature

This byte represents the cpu derivat of a hmc device (hmc status-menue)

| char  | Signature16 (hex) | MCU derivat  |
|-------|-------------------|--------------|
|  'G'  | ```97 52```       | ATxmega128C3 |
|  'H'  | ```97 48```       | ATxmega128D3 |
|  'I'  | ```97 51```       | ATxmega192C3 |
|  'J'  | ```97 49```       | ATxmega192D3 |      
|  'K'  | ```98 46```       | ATxmega256C3 |      
|  'L'  | ```98 44```       | ATxmega256D3 |      
|  'M'  | ```98 45```       | ATxmega384C3 |      
|  'N'  | ```98 47```       | ATxmega384D3 |      
|  '1'  | ```95 02```       | ATmega32     |      
|  '2'  | ```96 02```       | ATmega64     |      
|  '9'  | ```96 09```       | ATmega644    |      
|  'A'  | ```96 0a```       | ATmega644P   |      

- example status menu hmc2 with AMxmega256C3 :  
```>ID:54C1D657-K```    

## 1.5 BTStatus

... is a byte that represents the status of the bluetooth module

|  bit  | meaning             |                                   |
|-------|---------------------|-----------------------------------|
| 0     | bluetooth connected | 0 = disconnected, 1 = connected   |
| 1     | modul presence      | 0 = absent, 1 = present           |
| 2..3  | uart number         | 0 or 1                            |
| 4..7  | future use          |                                   |

## 1.6 Language codes

The 2-char language code ISO639-1 is used for identifying the language. The language-array length calculates

| code | language      |                            |
|------|---------------|----------------------------|
| de   | german        | deutsch                    |
| en   | english       | englisch                   |
| fr   | Français      | franzoesisch               |
| it   | Italiano      | Italienisch                |
| es   | Castellano    | Spanisch                   |
| pt   | Português     | Portugiesisch              |
| cz   | Cesky         | Tschechisch                |
| pl   | Polski        | Polnisch                   |
| ??   | 999 Internat. | international (Englisch)   |
| ru   | Russkix       | Russisch                   |

### 1.6.1 Language code Array

- example of an array with 10 lanugages looks like this
```
deenfritesptczpl??ru
```
applies to most devices 

## 1.7 Time/Date formats in protocols 🕒📅

### 1.7.1 Unix Timestamp (unsigned 32 bit LE)

A unix timestamp converter can be found on [www.unixtimestamp.com](https://www.unixtimestamp.com/)

### 1.7.2 short Timestamp string 

used format string : ```"dd.mm.yy HH:MM:SS"``` with CLI-Command ```"&M"``` or RCP-Command GET_MEASUREMENT_REQ

- example : 

```"26.05.30 10:56:05\0"``` (zero terminated string) -> ```32 36 2E 30 35 2E 33 30 20 31 30 3A 35 36 3A 30 35 00``` (hex)

<br>

# 2 RCP Commands >_

**Command Overview Table** :
| CMD (hex) | Command Name           | Description                                |  Chapter
|-----------|------------------------|--------------------------------------------|-----------
| ```00```  | PING                   | connection test or protocol detection      | [2.1](#21-rcp-ping_req-00-hex--fast-connection-test-or-protocol-detection)
| ```01```  | GET_STATUS             | no function implemented yet                | [2.2](#22-rcp-get_status_req-01-hex--only-responses---no-function-implemented-yet)
| ```20```  | SYSCMD                 | System command with sub-commands           | [2.3](#23-rcp-syscmd_req-20-hex--system-command-with-sub-commands)
| ```22```  | SET_CMDMODE            | set device command-mode                    | [2.4](#24-rcp-set_cmdmode-22-hex--set-device-command-mode)
| ```03```  | GET_MEASUREMENT        | get device measurement extended string     | [2.5](#25-rcp-get_measurement-03-hex--get-device-measurement-extended-string)
| ```04```  | GET_LANGUAGE           | get device languages                       | [2.6](#26-rcp-get_language-04-hex--get-device-language-array--device-language)
| ```24```  | SET_LANGUAGE           | set device language                        | [2.7](#27-rcp-set_language-24-hex--set-device-device-language)
| ```06```  | GET_DATETIME           | get date+time as unix-timestamp and string | [2.8](#28-rcp-get_datetime-06-hex--get-date--time-as-unix-timestamp-and-string)
| ```26```  | SET_DATETIME           | set date+time as unix-timestamp or string  | [2.9](#29-rcp-set_datetime-26-hex--set-date--time-via-unix-timestamp-or-string)
| ```08```  | GET_FNNAME             | get device calibration curve               | [2.10](#210-rcp-get_fnname-08-hex--get-device-calibration-curve-nroffnfncidx-and-string)
| ```28```  | SET_FN                 | set device calibration curve by index      | [2.11](#211-rcp-ping-short---fast-connection-test-without-serial-number)
| ```09```  | GET_SNNAME             |  Get device sensor name                    | [2.12](#212-rcp-get_snname-09-hex--get-device-sensor-name-string--nrofsensfncidx-and-string)
| ```0A```  | GET_FNARRAY            | get array of avaliable functions           | [2.13](#213-rcp-get_fnarray-0a-hex--get-device-function-array-of-avaliable-functions)
| ```0B```  | GET_SNARRAY             | get array of avaliable sensors            | [2.14](#214-rcp-get_snarray-0b-hex--get-device-sensors-array-of-avaliable-sensors)
| ```0C```  | GET_DEVICEINFO          | get device info structure                 | [2.15](#215-rcp-get_deviceinfo-0c-hex--get-device-info-structure)
| ```0D```  | GET_LSTIDX              | get m2h-parameters/settings               | [2.16](#216-get_lstidx-0d-hex--get-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
| ```2D```  | SET_LSTIDX              | set m2h-parameters/settings               | [2.17](#217-set_lstidx-2d-hex--set-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
| ```0E```  | GET_VARS                | get m2h-variables or array                | [2.18](#218-get_vars-0e-hex--get-m2h-variable-var-or-the-whole-var-array-via-sorted-pvars)

## 2.1 RCP PING_REQ ```00``` (hex) : fast connection test or protocol detection

### 2.1.1 RCP ping short - fast connection test without serial number 
- example plain (short) command
```
14:45:12.242 -> 01 00 00 00 01  
                [RCP_START + PING_REQ + payloadsize + CS]

14:45:12.577 <- 01 40 00 00 41
                [RCP_START + PING_CNF + payloadsize + CS]

14:45:12.579 <- 01 80 00 00 81 
                [RCP_START + PING_IND + payloadsize + CS]
```

### 2.1.2 RCP ping long - detection with serial number (Ping + '%' / Ping + '&&%')
- hmc2 in RCP-Mode @ Bluetooth
```
14:45:12.242 -> 25 01 00 01 00 00 00
                %  [PING_REQ LONG  ]

14:45:12.577 <- 01 40 00 00 41
                [PING_CNF    ]

14:45:12.579 <- 01 80 11 00 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 39 34 09 C4
                [PING_IND ] h  u  m  i  m  e  t  e  r           3  1  9  4    [CS]
```
- hmc2 in CLI-Mode @ Bluetooth
```
14:45:42.622 -> 25 01 00 01 00 00 00
                %  [PING_REQ LONG  ]

14:45:42.937 <- 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 39 34 09
                h  u  m  i  m  e  t  e  r           3  1  9  4
```

- hmc2 in RCP-Mode @ UART
```
14:45:12.242 -> 26 25 25 01 00 01 00 00 00
                &  %  %  [PING_REQ LONG  ]

14:45:12.577 <- 01 40 00 00 41
                [PING_CNF    ]

14:45:12.579 <- 01 80 11 00 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 39 34 09 C4
                [PING_IND ] h  u  m  i  m  e  t  e  r           3  1  9  4    [CS]
```
- example without detection:
```
14:45:12.242 -> 26 25 25
                &  %  %
xx:xx:xx.xxx -> no response from hmc !
    
```
- hmc2 in CLI-Mode @ &UART
```
14:45:42.622 -> 26 25 25 01 00 01 00 00 00
                &  %  %  [PING_REQ LONG  ]

14:45:42.937 <- 26 25 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 39 34 09
                &  %  h  u  m  i  m  e  t  e  r           3  1  9  4
```
- CLI-Mode @ Bluetooth: 
```
14:45:12.242 -> 25 01 00 00 00 01
                ------------
                explanation:
                25      ='%' : CLI command for serialnumber only
                01 00   = RCP_START + PING_REQ
                00 00   = 0  : payloadsize
                01      = CS : 01^00^00^00

14:45:42.937 <- 26 26 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20 20 34 34 30 35 09
                &  &  S  N  :     e  m  c  o                          4  4  0  5  \t
```
- CLI-Mode @ UART
```
14:45:12.242 -> 26 26 25 01 00 00 00 01
                ------------
                explanation:
                26      = '&' : activate CMD
                26      = '&' : send CMD
                25      = '%' : CLI command for serialnumber only

14:45:42.937 <- 01 00 00 00 01
                " 0x01 0x00 0x00 0x00 0x01 = PING_REQ<br>
```


## 2.2 RCP GET_STATUS_REQ ```01``` (hex) : only responses - no function implemented yet

### 2.2.1 example with payloadsize=0:
```
16:56:09.973 -> 01 01 00 00 00
                [RCP_START + GET_STATUS_REQ + payloadsize + CS]

16:56:10.152 -> 01 41 00 00 40
                [RCP_START + GET_STATUS_CNF + payloadsize + CS]

16:56:10.154 -> 01 81 00 00 80
                [RCP_START + GET_STATUS_IND + payloadsize + CS]
```

## 2.3 RCP SYSCMD_REQ ```20``` (hex) : System command with sub-commands

### 2.3.1 RcpSubSysCmdReset ```00``` (hex) : Hard Reset of HMC via watchdog

#### 2.3.1.1 example:
```
15:46:55.687 -> 01 20 01 00 00 20
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdReset + CS]

15:46:56.003 <- 01 60 01 00 00 60
                [RCP_START + SYSCMD_CNF + payloadsize + RcpSubSysCmdReset + CS]

15:46:56.010 <- 01 A0 01 00 00 A0
                [RCP_START + SYSCMD_IND + payloadsize + RcpSubSysCmdReset + CS]
```

### 2.3.2 RcpSubSysCmdPowerOff ```01``` (hex) : Power off HMC (same as pressing power-button)
⚠️ only avaliable for devices with Sleepmode

#### 2.3.2.1 working example - device with Sleepmode:
```
15:53:29.270 -> 01 20 01 00 01 21
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdPowerOff+ CS]

15:53:29.606 <- 01 60 01 00 01 61
                [RCP_START + SYSCMD_CNF + payloadsize + RcpSubSysCmdPowerOff + CS]

15:53:29.609 <- 01 A0 01 00 01 A1
                [RCP_START + SYSCMD_IND + payloadsize + RcpSubSysCmdPowerOff + CS]
```

#### 2.3.2.2 not working example - device without Sleepmode:
```
15:53:29.270 -> 01 20 01 00 01 21
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdPowerOff + CS]
                    
15:53:29.606 <- 01 E0 01 00 01 E1
                [RCP_START + SYSCMD_ERR + payloadsize + RcpSubSysCmdPowerOff + CS]
```

### 2.3.3 RcpSubSysCmdContrast ```02``` (hex) : set display contrast of HMC
value range contrast is 0-30 (15=default)

#### 2.3.3.1 example set contrast to 7:
```
16:05:08.133 -> 01 20 02 00 02 07 26
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdContrast + Value(=7) + CS]

16:05:08.312 <- 01 60 01 00 02 62
                [RCP_START + SYSCMD_CNF + payloadsize + RcpSubSysCmdContrast + CS]

16:05:08.314 <- 01 A0 01 00 02 A2
                [RCP_START + SYSCMD_IND + payloadsize + RcpSubSysCmdContrast + CS]

```
#### 2.3.3.2 example set contrast to 15:
```
16:05:08.133 -> 01 20 02 00 02 0F 2E
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdContrast + Value(=15) + CS]

16:05:08.312 <- 01 60 01 00 02 62
                [RCP_START + SYSCMD_CNF + payloadsize + RcpSubSysCmdContrast + CS]

16:05:08.314 <- 01 A0 01 00 02 A2
                [RCP_START + SYSCMD_IND + payloadsize + RcpSubSysCmdContrast + CS]
```

### 2.3.4 RcpSubSysCmdAdjust ```03``` (hex) : run adjust on HMC
⚠️ only avaliable on devices with adjust menu  

The timeout value varies on device but mostly it is 320 * 50 ms (~ 16 seconds)

#### 2.3.4.1 example with timeout + error:
```
16:13:17.674 -> 01 20 01 00 03 23
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdAdjust + CS]

16:13:17.978 <- 01 60 03 00 03 01 40 20
                [RCP_START + SYSCMD_CNF + payloadsize + RcpSubSysCmdAdjust + Timeout + CS]

16:13:34.018 <- 01 E0 01 00 03 E3
                [RCP_START + SYSCMD_ERR + payloadsize + RcpSubSysCmdAdjust + CS]
```
#### 2.3.4.2 example with no error:
```
16:13:17.674 -> 01 20 01 00 03 23
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdAdjust + CS]

16:13:17.978 <- 01 60 03 00 03 01 40 20
                [RCP_START + SYSCMD_CNF + payloadsize + RcpSubSysCmdAdjust + Timeout + CS]

16:13:19.034 <- 01 A0 01 00 03 A3 
                [RCP_START + SYSCMD_IND + payloadsize + RcpSubSysCmdAdjust + CS]
```
### 2.3.5 RcpSubSysCmdExitList ```04``` (hex)
- exit from lists or adjust menues

#### 2.3.5.1 example
```
16:25:53.033 -> 01 20 01 00 04 24
                [RCP_START + SYSCMD_REQ + payloadsize + RcpSubSysCmdExitList + CS]

16:25:53.686 <- 01 60 01 00 04 64
                [RCP_START + SYSCMD_CNF + payloadsize + RcpSubSysCmdExitList + CS]

16:25:53.688 <- 01 A0 01 00 04 A4
                [RCP_START + SYSCMD_IND + payloadsize + RcpSubSysCmdExitList + CS]
```

### 2.3.6 all other RcSubSys-commands ```05-ff``` (hex) : no respond from HMC

## 2.4 RCP SET_CMDMODE ```22``` (hex) : Set device command-mode

### 2.4.1 example : set to CLI mode
```
08:54:29.682 -> 01 22 01 00 00 22
                [RCP_START + SET_CMDMODE_REQ + payloadsize + CS]

08:54:30.073 <- 01 62 00 00 63
                [RCP_START + SET_CMDMODE_CNF + payloadsize + CS]

08:54:30.546 <- 01 A2 01 00 00 A2
                [RCP_START + SET_CMDMODE_IND + payloadsize + payload + CS]
```

### 2.4.2 example : set to RCP mode - mostly you have to send the command two times<br>
⚠️ this command is only accepted / processed in main-menu like all other 'CLI'-commands

```
08:59:26.973 -> 01 22 01 00 01 23
                [RCP_START + SET_CMDMODE_REQ + payloadsize + CS]

08:59:27.190 <- 01 62 00 00 63
                [RCP_START + SET_CMDMODE_CNF + payloadsize + CS]

08:59:27.670 <- 01 A2 01 00 01 A3
                [RCP_START + SET_CMDMODE_IND + payloadsize + payload + CS]
```

## 2.5 RCP GET_MEASUREMENT ```03``` (hex) : Get device measurement extended string
same string as [CLI-command](#3-cli-protocol-means-command-line-interface) ['&M'](#34-cli-command-measure-long-m) witch is a extended version of the CLI-command ['&m'](#33-cli-command-measure-short-m) - [see also](#3-cli-protocol-means-command-line-interface)

### 2.5.1 example with payloadsize=0 @ AMP500_M6 ( = device with LOG_SERIENNR Startstring : "SN: " ) :
```
12:37:41.580 -> 01 03 00 00 02
                [RCP_START + GET_MEASUREMENT_REQ + payloadsize + CS]

12:37:41.876 <- 01 43 00 00 42
                [RCP_START + GET_MEASUREMENT_CNF + payloadsize + CS]

12:37:41.879 <- 01 83 58 00 
                26 53 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20
                20 34 34 30 35 09 26 46 20 32 2E 34 26 54 20 33 34
                2E 30 B0 26 44 32 36 2E 30 35 2E 32 36 20 31 36 3A
                33 34 3A 35 33 26 58 41 50 35 30 30 2D 4D 36 26 6E
                31 34 26 4E 52 65 66 65 72 65 6E 7A 26 54 45 44 31
                42 0D 0A 6B
               "&SSN: emco        4405<\t>&F 2.4&T 34.0°&D26.05.26"
               "16:34:53&XAP500-M6&n14&NReferenz&TED1B<\r><\n>"
               [RCP_START + GET_MEASUREMENT_IND + payloadsize + payload + CS]
```
- explanation of response GET_MEASUREMENT_IND :

    | data (string marked by "")  | function                       | additional note                             |
    |-----------------------------|--------------------------------|---------------------------------------------|
    | ```01```                    | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```83```                    | GET_MEASUREMENT_IND            | indication of GET_MEASUREMENT_REQ           |
    | ```58 00 ```                | payloadsize (LSB first) = 88   | [see](#12-rcp-structure)                    |
    | **start CLI command part**  |
    | ```"&S"```                  | marking tag serialnumber       |                                             |
    | ```"SN: "```                | LOG_SERIENNR Startstring       |                                             |
    | ```"emco        4405"```    | device serialnumber            |                                             |
    | ```"<\t>"```                | tabulator                      | marks the end of serialnumber-tag           |
    | ```"&F 2.4"```              | tag F : moisture level         | decimal string value like on display        |
    | ```"&T 34.0°"```            | tag T : temperature            | decimal string value + unit like on display |
    | ```"&D26.05.26 16:34:53"``` | tag D : timestamp string       | independent from device language            |
    | ```"&XAP500-M6"```          | tag X : devicename string      |                                             |
    | ```"&n14"```                | tag n : CC-index in hex        | for active calibration curve                |
    | ```"&NReferenz"```          | tag N : CC-name                | for active calibration curve                |
    | ```"&TED1B"```              | tag T : cli checksum in hex    | [see](#31-cli-checksum-calculation)         |
    | ```"<\r><\n>"```            | end of line/message            |                                             |
    | **end CLI command part**    |
    | ```6B```                    | RCP checksum                   | [see](#13-rcp-checksum)

### 2.5.2 example with payloadsize=0 @ FS3 Device :
```
17:01:12.398 -> 01 03 00 00 02
                [RCP_START + GET_MEASUREMENT_REQ + payloadsize + CS]

17:01:12.736 <- 01 43 00  00 42
                [RCP_START + GET_MEASUREMENT_CNF + payloadsize + CS]

17:01:12.739 <- 01 83 4F 00 
                26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31
                39 34 09 26 46 37 39 2E 38 26 54 20 32 38 2E 30
                B0 26 44 32 36 2E 30 35 2E 32 37 20 31 36 3A 32
                39 3A 35 38 26 58 46 53 33 26 6E 31 41 26 4E 52
                65 66 65 72 65 6E 7A 26 54 45 44 35 34 0D 0A 6F
               "&Shumimeter   3194<\t>&F79.8&T 28.0°&D26.05.27 "
               "16:29:58&XFS3&n1A&NReferenz&TED54<\r><\n>"
               [RCP_START + GET_MEASUREMENT_IND + payloadsize + payload + CS]
```
- explanation of response GET_MEASUREMENT_IND :

    | data (string marked by "")  | function                       | additional note                             |
    |-----------------------------|--------------------------------|---------------------------------------------|
    | ```01```                    | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```83```                    | GET_MEASUREMENT_IND            | indication of GET_MEASUREMENT_REQ           |
    | ```4F 00 ```                | payloadsize (LSB first) = 79   | [see](#12-rcp-structure)                    |
    | **start CLI command part**  |
    | ```"&S"```                  | marking tag serialnumber       |                                             |
    | ```"humimeter   3194"```    | device serialnumber            |                                             |
    | ```"<\t>"```                | tabulator                      | marks the end of serialnumber-tag           |
    | ```"&F79.8"```              | tag F : moisture level         | decimal string value like on display        |
    | ```"&T 28.0°"```            | tag T : temperature            | decimal string value + unit like on display |
    | ```"&D26.05.27 16:29:58"``` | tag D : timestamp string       | independent from device language            |
    | ```"&XFS3"```               | tag X : devicename string      |                                             |
    | ```"&n1A"```                | tag n : CC-index in hex        | for active calibration curve                |
    | ```"&NReferenz"```          | tag N : CC-name                | for active calibration curve                |
    | ```"&TED54"```              | tag T : cli checksum in hex    | [see](#31-cli-checksum-calculation)         |
    | ```"<\r><\n>"```            | end of line/message            |                                             |
    | **end  CLI command part**   |
    | ```6F```                    | RCP checksum                   | [see](#13-rcp-checksum)

## 2.6 RCP GET_LANGUAGE ```04``` (hex) : Get device language array + device language

### 2.6.1 example with payloadsize=0 on FS3 Device :
```
17:18:24.195 -> 01 04 00 00 05
                [RCP_START + GET_LANGUAGE_REQ + payloadsize + CS]

17:18:24.570 <- 01 44 00 00 45
                [RCP_START + GET_LANGUAGE_CNF + payloadsize + CS]

17:18:24.571 <- 01 84 16 00 0A 00 64 65 65 6E 66 72 69 74 65 73 70 74 63 7A 70 6C 3F 3F 72 75 8A
                [RCP_START + GET_LANGUAGE_IND + payloadsize + payload + CS]

```
- explanation of response GET_LANGUAGE_IND :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```84```                         | GET_LANGUAGE_IND               | indication of GET_LANGUAGE_REQ              |
    | ```16 00 ```                     | payloadsize (LSB first) = 22   | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```0A```                         | 1 byte number of languages     | = 10                                        |
    | ```00```                         | 1 byte active language index   | = 0 (in this case german)                   |
    | ```64 65 65 6E 66 72 69 74 65 73 70 74 63 7A 70 6C 3F 3F 72 75``` | (number of languages * 2) bytes   | = "deenfritesptczpl??ru" [see](#161-language-code-array) |
    | **end  RCP payload part**        |
    | ```43```                         | RCP checksum                   | [see](#13-rcp-checksum)

## 2.7 RCP SET_LANGUAGE ```24``` (hex) : Set device device language

### 2.7.1 example
```
17:32:05.769 -> 01 24 01 00 01 25
                [RCP_START + SET_LANGUAGE_REQ + payloadsize + payload + CS]

17:32:06.099 <- 01 64 00 00 65
                [RCP_START + SET_LANGUAGE_CNF + payloadsize + CS]

17:32:06.101 <- 01 A4 00 00 A5
                [RCP_START + SET_LANGUAGE_IND + payloadsize + CS]
```
- explanation of request SET_LANGUAGE_REQ :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```24```                         | SET_LANGUAGE_REQ               |                                             |
    | ```01 00```                      | payloadsize (LSB first) = 1    | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```01```                         | 1 byte languages index         | = 1 : in this case : english                |
    | **end  RCP payload part**        |
    | ```25```                         | RCP checksum                   | [see](#13-rcp-checksum)

## 2.8 RCP GET_DATETIME ```06``` (hex) : Get date + time as unix-timestamp and string

### 2.8.1 example
```
09:05:44.438 -> 01 06 00 00 07
                [RCP_START + GET_DATETIME_REQ + payloadsize + CS]

09:05:44.773 <- 01 46 00 00 47
                [RCP_START + GET_DATETIME_CNF + payloadsize + CS]

09:05:44.774 <- 01 86 16 00 45 C2 1A 6A 32 36 2E 30 35 2E 33 30 20 31
                30 3A 35 36 3A 30 35 00 43
                [RCP_START + GET_DATETIME_IND + payloadsize + payload + CS]
```
- explanation of response GET_DATETIME_IND :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```86```                         | GET_DATETIME_IND               | indication of GET_DATETIME_REQ              |
    | ```16 00 ```                     | payloadsize (LSB first) = 22   | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```45 C2 1A 6A```                | unix-timestamp 32 bit - LE     | = 1780138565 ^ 30.06.2026 10:56:05 GMT      |
    | ```32 36 2E 30 35 2E 33 30 20``` | timestamp string : "dd.mm.yy " | = "26.05.30 "                               |
    | ```31 30 3A 35 36 3A 30 35 00``` | "HH:MM:SS", zero terminated    | = "10:56:05" 00                             |
    | **end  RCP payload part**        |
    | ```43```                         | RCP checksum                   | [see](#13-rcp-checksum)


## 2.9 RCP SET_DATETIME ```26``` (hex) : Set date + time via unix-timestamp or string

### 2.9.1 example by unix-timestamp
```
09:20:07.995 -> 01 26 04 00 B0 18 AF 69 4D
                [RCP_START + SET_DATETIME_REQ + payloadsize + payload + CS] 
 
09:20:08.364 <- 01 66 00 00 67 
                [RCP_START + SET_DATETIME_CNF + payloadsize + CS]

09:20:08.367 <- 01 A6 00 00 A7 
                [RCP_START + SET_DATETIME_INF + payloadsize + CS]
```

- explanation of request SET_DATETIME_REQ by unix-timestamp :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```26```                         | SET_DATETIME_REQ               |                                             |
    | ```04 00```                      | payloadsize (LSB first) = 4    | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```B0 18 AF 69```                | 4 byte / 32 bit - LE unix-timestamp | = 1773082800 ^ 09.03.2026 19:00:00 GMT |
    | **end  RCP payload part**        |
    | ```17```                         | RCP checksum                   | [see](#13-rcp-checksum)


### 2.9.2 example by date + time string
```
12:44:18.434 -> 01 26 11 00 32 36 2E 30 36 2E 30 32 20 31 32 3A 34 33 3A 35 30 17
                [RCP_START + SET_DATETIME_REQ + payloadsize + payload + CS]

12:44:18.917 <- 01 66 00 00 67
                [RCP_START + SET_DATETIME_CNF + payloadsize + CS]

12:44:18.920 <- 01 A6 00 00 A7
                [+RCP_STARTSET_DATETIME_INF + payloadsize + CS]
```

- explanation of request SET_DATETIME_REQ by string :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```26```                         | SET_DATETIME_REQ               |                                             |
    | ```11 00```                      | payloadsize (LSB first) = 17   | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```32 36 2E 30 36 2E 30 32 20 31 32 3A 34 33 3A 35 30``` | 17 byte time/date string | = "26.06.02 12:43:50"     |
    | **end  RCP payload part**        |
    | ```17```                         | RCP checksum                   | [see](#13-rcp-checksum)


## 2.10 RCP GET_FNNAME ```08``` (hex) : Get device calibration curve: NrOfFn,FncIdx and string 

optional get string in selected language by 1st payload byte

### 2.10.1 example get active calibration curve in active language
```
13:30:12.346 -> 01 08 00 00 09
                [RCP_START + GET_FNNAME_REQ + payloadsize + CS]

13:30:12.534 <- 01 48 00 00 49
                [RCP_START + GET_FNNAME_CNF + payloadsize + CS]

13:30:12.537 <- 01 88 23 00 
                1B 0B 32 38 35 67 20 52 6F 68 6B 61 66 66 65 65 20 62 
                65 68 61 6E 64 65 6C 74 2F 67 65 73 63 68 E4 6C 74 6D
                [RCP_START + GET_FNNAME_IND + payloadsize + payload + CS]
```
- explanation of response GET_FNNAME_IND :   

    | data (string marked by "")       | function                        | additional note                          |
    |----------------------------------|---------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)  | [see](#12-rcp-structure)                 |
    | ```88```                         | GET_FNNAME_IND                  |                                          |
    | ```23 00```                      | payloadsize (LSB first) = 35    | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```1B```                         | 1 byte NrOfFn                   | = 27 : nr of calibration curves+sensors  | 
    | ```0B```                         | 1 byte active calibration curve | = 11 : index of active calibration curve | 
    | ```32 38 35 67 20 52 6F 68 6B 61 66 66 65 65 20 62 65 68 61 6E 64 65 6C 74 2F 67 65 73 63 68 E4 6C 74``` | n byte active calibration curve string | = "285g Rohkaffee behandelt/geschält" | 
    | **end  RCP payload part**        |
    | ```6D```                         | RCP checksum                    | [see](#13-rcp-checksum)

### 2.10.2 example get active calibration curve in given language
```
14:13:51.390 -> 01 08 01 00 01 09
                [RCP_START + GET_FNNAME_REQ + payloadsize + payload + CS]

14:13:51.557 <- 01 48 00 00 49
                [RCP_START + GET_FNNAME_CNF + payloadsize + CS]

14:13:51.558 <- 01 88 23 00 
                1B 0B 32 38 35 67 20 52 61 77 20 63 6F 66 66 65 65 20 
                70 72 6F 63 65 73 73 65 64 2F 73 68 65 6C 6C 65 64 B0
                [RCP_START + GET_FNNAME_IND + payloadsize + payload + CS]
```
    
- explanation of request GET_FNNAME_REQ :

    | data (string marked by "")       | function                        | additional note                          |
    |----------------------------------|---------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)  | [see](#12-rcp-structure)                 |
    | ```08```                         | GET_FNNAME_REQ                  |                                          |
    | ```01 00```                      | payloadsize (LSB first) = 01    | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```01```                         | 1 byte language index           | = 1 : in this case english               | 
    | **end  RCP payload part**        |
    | ```09```                         | RCP checksum                    | [see](#13-rcp-checksum)

- explanation of response GET_FNNAME_IND :

    | data (string marked by "")       | function                        | additional note                          |
    |----------------------------------|---------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)  | [see](#12-rcp-structure)                 |
    | ```88```                         | GET_FNNAME_IND                  |                                          |
    | ```23 00```                      | payloadsize (LSB first) = 35    | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```1B```                         | 1 byte NrOfFn                   | = 27 : nr of calibration curves+sensors  | 
    | ```0B```                         | 1 byte active calibration curve | = 11 : index of active calibration curve | 
    | ```32 38 35 67 20 52 61 77 20 63 6F 66 66 65 65 20 70 72 6F 63 65 73 73 65 64 2F 73 68 65 6C 6C 65 64``` | n byte active calibration curve string | = "285g Raw coffee processed/shelled" | 
    | **end  RCP payload part**        |
    | ```B0```                         | RCP checksum                    | [see](#13-rcp-checksum)

### 2.10.3 example get different calibration curve in given language
```
14:27:33.813 -> 01 08 02 00 01 1A 10
                [RCP_START + GET_FNNAME_REQ + payloadsize + payload + CS]

14:27:34.107 <- 01 48 00 00 49
                [RCP_START + GET_FNNAME_CNF + payloadsize + CS]

14:27:34.108 <- 01 88 0B 00 1B 1A 52 65 66 65 72 65 6E 63 65 C8
                [RCP_START + GET_FNNAME_IND + payloadsize + payload + CS]
```

- explanation of request GET_FNNAME_REQ : 

    | data (string marked by "")       | function                        | additional note                          |
    |----------------------------------|---------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)  | [see](#12-rcp-structure)                 |
    | ```08```                         | GET_FNNAME_REQ                  |                                          |
    | ```02 00```                      | payloadsize (LSB first) = 01    | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```01```                         | 1 byte language index           | = 1 : in this case english               | 
    | ```1A```                         | 1 byte calibration curve index  | = 26                                     | 
    | **end  RCP payload part**        |
    | ```10```                         | RCP checksum                    | [see](#13-rcp-checksum)

- explanation of response GET_FNNAME_IND :

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```88```                         | GET_FNNAME_IND                    |                                          |
    | ```0B 00```                      | payloadsize (LSB first) = 11      | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```1B```                         | 1 byte count calibration curves   | = 27                                     |
    | ```1A```                         | 1 byte calibration curve index    | = 26                                     |
    | ```52 65 66 65 72 65 6E 63 65``` | selected calibration curve string | = "Reference"                            |
    | **end  RCP payload part**        |
    | ```C8```                         | RCP checksum                      | [see](#13-rcp-checksum)

## 2.11 RCP SET_FN [0x28]: Set device calibration curve by index (=1st payload byte)

### 2.11.1 example set calibration curve index to ...
```
14:45:52.923 -> 01 28 01 00 14 3C
                [RCP_START + SET_FN_REQ + payloadsize + payload + CS]

14:45:53.261 <- 01 68 00 00 69
                [RCP_START + SET_FN_CNF + payloadsize + CS]

14:45:53.264 <- 01 A8 01 00 14 BC
                [RCP_START + SET_FN_IND + payloadsize + payload + CS]
```

- explanation of request SET_FN_REQ :  

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```28```                         | SET_FN_REQ                        |                                          |
    | ```01 00```                      | payloadsize (LSB first) = 1       | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```1A```                         | 1 byte calibration curve index    | = 20 : on this device ^ 'Reference'      |
    | **end  RCP payload part**        |
    | ```3C```                         | RCP checksum                      | [see](#13-rcp-checksum)

- explanation of response SET_FN_IND :

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```A8```                         | SET_FN_IND                        |                                          |
    | ```01 00```                      | payloadsize (LSB first) = 1       | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```14```                         | 1 byte calibration curve index    | = 20 : on this device ^ 'Reference'      |
    | **end  RCP payload part**        |
    | ```BC```                         | RCP checksum                      | [see](#13-rcp-checksum)
    
### 2.11.2 example set function to value out of range causes error message
```
    ...
```

## 2.12 RCP GET_SNNAME ```09``` (hex) : Get device sensor name (string) : NrOfSens,FncIdx and string
optional get string in selected language by 1st payload byte and 2nd byte as custom index instead of actual selected optional get string in selected language by 1st payload byte

### 2.12.1 example get actual sensor in active language
```
15:01:47.804 -> 01 09 00 00 08
                [RCP_START + GET_SNNAME_REQ + payloadsize + CS]
                    
15:01:48.112 <- 01 49 00 00 48
                [RCP_START + GET_SNNAME_CNF + payloadsize + CS]

15:01:48.119 <- 01 89 05 00 01 1B 46 53 33 B1
                [RCP_START + GET_SNNAME_IND + payloadsize + payload + CS]
```
- explanation of response GET_SNNAME_IND :

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```89```                         | GET_SNNAME_IND                    |                                          |
    | ```05 00```                      | payloadsize (LSB first) = 5       | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```01```                         | NrOfSens = 1                      |                                          |
    | ```1B```                         | sensor = 27 (curve index)         |                                          |
    | ```46 53 33```                   | 3 byte in this case               | = "FS3"                                  |
    | **end  RCP payload part**        |
    | ```B1```                         | RCP checksum                      | [see](#13-rcp-checksum)
    
### 2.12.2 example get actual sensor in given language
```
15:15:35.826 -> 01 09 01 00 01 08
                [RCP_START + GET_SNNAME_REQ + payloadsize + payload +CS]

15:15:36.122 <- 01 49 00 00 48
                [RCP_START + GET_SNNAME_CNF + payloadsize + CS]

15:15:36.123 <- 01 89 05 00 01 1B 46 53 33 B1
                [RCP_START + GET_SNNAME_IND + payloadsize + payload +CS]
```
- explanation of request GET_SNNAME_REQ :

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```09```                         | GET_SNNAME_REQ                    |                                          |
    | ```01 00```                      | payloadsize (LSB first) = 1       | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```01```                         | language index = 1                |  in this case 1 = 'en' means english     |
    | **end  RCP payload part**        |
    | ```08```                         | RCP checksum                      | [see](#13-rcp-checksum)

- explanation of response GET_SNNAME_IND :

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```89```                         | GET_SNNAME_IND                    |                                          |
    | ```05 00```                      | payloadsize (LSB first) = 5       | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```01```                         | NrOfSens = 1                      |                                          |
    | ```1B```                         | sensor = 27 (curve index)         |                                          |
    | ```46 53 33```                   | 3 byte in this case               | = "FS3"                                  |
    | **end  RCP payload part**        |
    | ```B1```                         | RCP checksum                      | [see](#13-rcp-checksum)

### 2.12.3 example get different sensor in given language
```
...
```

## 2.13 RCP GET_FNARRAY ```0A``` (hex) : Get device function array of avaliable functions 
where in the response message the 1st byte contains NrOfFn, 2nd byte - active FncIdx  

### 2.13.1 example
```
15:22:33.490 -> 01 0A 00 00 0B
                [RCP_START + GET_FNARRAY_REQ + payloadsize + CS]

15:22:33.788 -> 01 4A 00 00 4B
                [RCP_START + GET_FNARRAY_CNF + payloadsize + CS]

15:22:33.848 <- 01 8A 1E 00 1B 14 1B 00 01 02 03 04 05 06 07 08 09 0A 0B 
                0C 0D 0E 0F 10 11 12 13 14 15 16 17 18 19 1A 9A
                [RCP_START + GET_FNARRAY_IND + payloadsize + payload + CS]
```

- explanation of response GET_FNARRAY_IND :
    
    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```8A```                         | GET_FNARRAY_IND                   |                                          |
    | ```1E 00```                      | payloadsize (LSB first) = 30      | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```1B```                         | = 27                              |                                          |
    | ```14```                         | = 20                              |                                          |
    | ```1B```                         | = 27                              |                                          |
    | ```00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12 13 14 15 16 17 18 19 1A``` | 27 bytes in this case  | = Byte Array of avaliable Calibration Curves |
    | **end  RCP payload part**        |
    | ```9A```                         | RCP checksum                      | [see](#13-rcp-checksum)

## 2.14 RCP GET_SNARRAY ```0B``` (hex) : Get device sensors array of avaliable sensors

### 2.14.1 example get sensor array in active language
```
15:29:28.065 -> 01 0B 00 00 0A
                [RCP_START + GET_SNARRAY_REQ + payloadsize + CS]

15:29:28.400 <- 01 4B 00 00 4A
                [RCP_START + GET_SNARRAY_CNF + payloadsize + CS]

15:29:28.453 <- 01 8B 16 00 1B 14 1B 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12 9B
                [RCP_START + GET_SNARRAY_IND + payloadsize + payload + CS]
```

- explanation of response GET_SNARRAY_IND :
    
    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```8B```                         | GET_SNARRAY_IND                   |                                          |
    | ```16 00```                      | payloadsize (LSB first) = 22      | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```1B```                         | = 27                              |                                          |
    | ```14```                         | = 20                              |                                          |
    | ```1B```                         | = 27                              |                                          |
    | ```00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12``` | 27 bytes in this case  | = Byte Array of avaliable Calibration Curves |
    | **end  RCP payload part**        |
    | ```9A```                         | RCP checksum                      | [see](#13-rcp-checksum)

### 2.14.2 example get sensor array in given language
```
```

## 2.15 RCP GET_DEVICEINFO ```0C``` (hex) : Get device info structure 
!!! subcommands by 1st byte are in development

### 2.15.1 example
```
15:35:53.617 -> 01 0C 00 00 0D
                [RCP_START + GET_DEVICEINFO_REQ + payloadsize + CS]

15:35:53.957 <- 01 4C 00 00 4D
                [RCP_START + GET_DEVICEINFO_CNF + payloadsize + CS]

15:35:53.960 <- 01 8C 60 00 20 20 32 2E 33 30 31 00 68 75 6D 69 6D 65
                74 65 72 20 20 20 33 31 39 34 00 4B 57 D6 C1 54 31 64 
                66 66 61 66 31 00 00 00 00 00 00 00 00 00 46 53 33 5F 
                55 53 42 5F 54 45 53 54 00 00 00 00 00 00 00 00 00 00
                00 00 00 00 00 00 00 00 00 00 0A 00 07 1B 14 01 1B 04
                03 01 00 00 07 64 C9 51 1E 0F 22
                [RCP_START + GET_DEVICEINFO_IND + payloadsize + payload + CS]
```
- explanation of response GET_DEVICEINFO_IND :

    | data (string marked by "")       | function                             | additional note                           |
    |----------------------------------|--------------------------------------|-------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)       | [see](#12-rcp-structure)                  |
    | ```8C```                         | GET_DEVICEINFO_IND                   | indication of GET_DEVICEINFO_REQ          |
    | ```60 00 ```                     | payloadsize (LSB first) = 96         | [see](#12-rcp-structure)                  |
    | **start RCP payload part**       |
    | ```20 20 32 2E 33 30 31 00```    | 7 bytes revision, string             | = " 2.301" + 00                           |
    | ```68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 39 34 00``` | 17 byte serialnumber, string | = "humimeter   3194" + 00 |
    | ```4B```                         | 1 byte MCU signature ='K'            | [see](#14-one-byte-mcu-signature)           |
    | ```57 D6 C1 54```                | 4 bytes DeviceID / 32bit (LE)        | = 0x54C1D657                              |
    | ```31 64 66 66 61 66 31 00 00 00 00 00 00 00 00 00```    | 16 byte string, git-hash     | = "1dffaf1" + 00 ( x 9)   |
    | ```46 53 33 5F 55 53 42 5F 54 45 53 54 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00``` | 32 byte string, m2h name | "FS3_USB_TEST" filled up with 0x00 |
    | ```0A```                         | 1 byte sNrOfLanguages                | = 10 : default on most devives            |
    | ```00```                         | 1 byte dLanguage act.language index  | = 0  : in this case 'deutsch'             |
    | ```07```                         | 1 byte sNrOfCheckFunctions           | = 7                                       |
    | ```1B```                         | 1 byte sNrOfFunctions                | = 27                                      |
    | ```14```                         | 1 byte active calibration curve      | = 20                                      |
    | ```01```                         | 1 byte sNrOfSensors                  | = 1  : number of supported sensors        |
    | ```1B```                         | 1 byte dSensor                       | = 27 : NrOfFunctions + act.sensor index   |
    | ```04```                         | 1 byte sMaxNrOfFncs                  | = 4                                       |
    | ```03```                         | 1 byte sMaxNrOfSens                  | = 3                                       |
    | ```01```                         | 1 byte sMaxOfModes                   | = 1                                       |
    | ```00```                         | 1 byte dUserLevel                    | = 0                                       |
    | ```00```                         | 1 byte IsAdmin                       | = 0  : Admin level (0, 1 or 2)            |
    | ```07```                         | 1 byte BTStatus                      | = 7  : [see](#15-btstatus)                |
    | ```64```                         | 1 byte Battery level in percent      | = 100 % : range 0-100%                    |
    | ```C9 51```                      | 2 byte / int16 LE Battery Level      | = 20937 / 4096 = 5.112 V                  |
    | ```1E```                         | 1 byte max display contrast          | = 30                                      |
    | ```0F```                         | 1 byte display contrast              | = 15 : range 0-max display contrast       |
    | **end  RCP payload part**        |
    | ```22```                         | RCP checksum                         | [see](#13-rcp-checksum)

## 2.16 GET_LSTIDX ```0D``` (hex) : Get LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx
!!! subcommands by 1st byte are in development

### 2.16.1 example : ⏳to be documented later
```
    [RCP_START + GET_LSTIDX_REQ + payloadsize + CS]
    [RCP_START + GET_LSTIDX_CNF + payloadsize + CS]
    [RCP_START + GET_LSTIDX_INF + payloadsize +payload +  CS]
```

## 2.17 SET_LSTIDX ```2D``` (hex) : set LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx
the 1st byte contains the index and 2nd byte contains the value

### 2.17.1 example : ⏳to be documented later
```
    [RCP_START + SET_LSTIDX_REQ + payloadsize + CS]
    [RCP_START + SET_LSTIDX_CNF + payloadsize + CS]
    [RCP_START + SET_LSTIDX_INF + payloadsize +payload +  CS]
```
## 2.18 GET_VARS ```0E``` (hex) : Get m2h-variable Var or the whole Var-Array via sorted pVars
or only a single value if payload-size = 1

### 2.18.1 example : ⏳to be documented later
```
    [RCP_START + GET_VARS_REQ + payloadsize + CS]
    [RCP_START + GET_VARS_CNF + payloadsize + CS]
    [RCP_START + GET_VARS_INF + payloadsize + payload + CS]
```
<br>

# 3 CLI Protocol (means Command Line Interface)
This is the legacy protocol for communicating with HMC1 and HMC2 sensor devices.  
It is ASCII based and also uses some control caracters like:

| abbreviation | description       | hexadecimal |
|--------------|-------------------|-------------|
|   \<SOH>     | Start of Heading  | ```0x01```  |
|   \<STX>     | Start of Text     | ```0x02```  |
|   \<ENQ>     | Enquiry           | ```0x05```  |
|   <\t>       | Tabulator         | ```0x09```  |
|   <\n>       | Line Feed         | ```0x0A```  |
|   <\r>       | Carriage Return   | ```0x0D```  |

Command responds are normally introduced by a Tag-marker that is followed by
a value. The messages are generally secured by a checksum.  

A host->device command introduced by '&' character also selects the used uart for commands - specially for uarts that not the default command interfaces (i.e bluetooth). The default uart (normally usb-uart) is selected after power up.

## 3.1 CLI checksum calculation
The checksum is stored in word (16 bit).  
To calculate it you have to acummulate all character (bytes) of your command line to send (or receive) exept the checksum and its tag '&T' ('&C' only on LF-TD devices). Afterwards XOR the sum with FFFF.

## 3.2 CLI Ping short '&' (without Serialnumber)

### 3.2.1 example : hmc2 in CLI-Mode @ Bluetooth and UART
```
14:45:42.622 -> 26
                & 
14:45:42.937 <- 26 25
                &
```
- hmc2 in RCP-Mode @ Bluetooth and UART
```
14:45:42.622 -> 26
                & 
xx:xx:xx.xxx : no response from hmc !
```

## 3.3. CLI Command Measure short '&m'

### 3.3.1 example @ AMP500_M6 ( = device with LOG_SERIENNR Startstring : "SN: " )
```
10:14:51.293 -> 26 6D
                "&m"

10:14:51.570 <- 26 6D
                "&m"

10:14:51.630 <- 26 53 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20 20 34 34 30 35 09
                26 46 20 32 2E 34 26 54 20 33 34 2E 30 B0 26 54 46 37 45 32 0D 0A
                "&SSN: emco        4405<\t>&F 2.4&T 34.0°&TF7E2<\r><\n>"
```
- explanation of response from ```"&m"``` :
    
    | string (marked by "")       | function                      | additional note                             |
    |-----------------------------|-------------------------------|---------------------------------------------|
    | ```"&S"```                  | marking tag serialnumber      |                                             |
    | ```"SN: "```                | LOG_SERIENNR Startstring      |                                             | 
    | ```"emco        4405"```    | device serialnumber           |                                             |
    | ```"<\t>"```                | tabulator                     | marks the end of serialnumber-tag           |
    | ```"&F 2.4"```              | tag F : moisture level        | decimal string value like on display        |
    | ```"&T 34.0°"```            | tag T : temperature           | decimal string value + unit like on display |
    | ```"&TF7E2"```              | tag T : cli checksum in hex   | [see](#31-cli-checksum-calculation)         | 
    | ```"<\r><\n>"```            | end of line/message           |                                             |


## 3.4. CLI Command Measure long '&M'

! note that the tags and values vary on different devices !

### 3.4.1 example @ AMP500_M6 ( = device with LOG_SERIENNR Startstring : "SN: " )
```
10:14:51.293 -> 26 6D
                "&M"

10:14:51.570 <- 26 4D
                "&M"
                [echoed command] : this will be not part of the checksum !

10:14:51.630 <- 26 53 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20 20 34 34 30 35 09
                26 46 20 32 2E 34 26 54 20 33 34 2E 30 B0 26 44 32 36 2E 30 35 2E 32
                36 20 31 35 3A 31 34 3A 32 33 26 58 41 50 35 30 30 2D 4D 36 26 6E 31 
                34 26 4E 52 65 66 65 72 65 6E 7A 26 54 45 44 32 31 0D 0A
                "&SSN: emco        4405<\t>&F 2.4&T 34.0°&D26.05.26 15:14:23&XAP500-M6
                &n14&NReferenz&TED21<\r><\n>"
```
- explanation of response from ```"&M"``` :

    | string (marked by "")       | function                      | additional note                             |
    |-----------------------------|-------------------------------|---------------------------------------------|
    | ```"&S"```                  | marking tag serialnumber      |                                             |
    | ```"SN: "```                | LOG_SERIENNR Startstring      |                                             |
    | ```"emco        4405"```    | device serialnumber           |                                             |
    | ```"<\t>"```                | tabulator                     | marks the end of serialnumber-tag           |
    | ```"&F 2.4"```              | tag F : moisture level        | decimal string value like on display        |
    | ```"&T 34.0°"```            | tag T : temperature           | decimal string value + unit like on display |
    | ```"&D26.05.26 15:14:23"``` | tag D : timestamp string      | independent from device language            |
    | ```"&XAP500-M6"```          | tag X : devicename string     |                                             |
    | ```"&n14"```                | tag n : CC-index in hex       | for active calibration curve                |
    | ```"&NReferenz"```          | tag N : CC-name               | for active calibration curve                |
    | ```"&TED21"```              | tag T : cli checksum in hex   | [see](#31-cli-checksum-calculation)         |
    | ```"<\r><\n>"```            | end of line/message           |                                             |


## 4. Table of Contents
<!-- TOC -->

- [RCP Protocol Command Interface](#rcp-protocol-command-interface)
    - [History](#history-)
    - [Requirements](#requirements-)
    - [Supported Commands ✅>_](#supported-commands-_)
    - [Future Commands 🔮>_](#future-commands-_)
    - [1. General](#1-general)
        - [1.1 Abbreviations](#11-abbreviations)
        - [1.2 RCP Structure](#12-rcp-structure)
        - [1.3 RCP Checksum](#13-rcp-checksum)
        - [1.4 one byte MCU signature](#14-one-byte-mcu-signature)
        - [1.5 BTStatus](#15-btstatus)
        - [1.6 Language codes](#16-language-codes)
            - [1.6.1 Language code Array](#161-language-code-array)
        - [1.7 Time/Date formats in protocols](#17-timedate-formats-in-protocols-)
        - [1.7.1 Unix Timestamp unsigned 32 bit LE](#171-unix-timestamp-unsigned-32-bit-le)
        - [1.7.2 short Timestamp string](#172-short-timestamp-string)
    - [2. RCP Commands >_](#2-rcp-commands-_)
        - [2.1 RCP PING_REQ 00 hex : fast connection test or protocol detection](#21-rcp-ping_req-00-hex--fast-connection-test-or-protocol-detection)
            - [2.1.1 RCP Protocol ping short - fast connection test without serial number](#211-rcp-ping-short---fast-connection-test-without-serial-number)
            - [2.1.2 RCP Protocol ping long - detection with serial number Ping + '%' / Ping + '&&%'](#212-rcp-ping-long---detection-with-serial-number-ping----ping--)
        - [2.2 RCP GET_STATUS_REQ 01 hex : only responses - no function implemented yet](#22-rcp-get_status_req-01-hex--only-responses---no-function-implemented-yet)
            - [2.2.1 example get different sensor in given language](#221-example-with-payloadsize0)
        - [2.3 RCP SYSCMD_REQ 20 hex : System command with sub-commands]
        (#23-rcp-syscmd_req-20-hex--system-command-with-sub-commands)
            - [2.3.1 RcpSubSysCmdReset 00 hex : Hard Reset of HMC via watchdog](#231-rcpsubsyscmdreset-00-hex--hard-reset-of-hmc-via-watchdog)
                - [2.3.1.1 example:](#2311-example)
            - [2.3.2 RcpSubSysCmdPowerOff 01 hex : Power off HMC same as pressing power-button](#232-rcpsubsyscmdpoweroff-01-hex--power-off-hmc-same-as-pressing-power-button)
                - [2.3.2.1 working example - device with Sleepmode:](#2321-working-example---device-with-sleepmode)
                - [2.3.2.2 not working example - device without Sleepmode](#2322-not-working-example---device-without-sleepmode)
            - [2.3.3 RcpSubSysCmdContrast 02 hex : set display contrast of HMC](#233-rcpsubsyscmdcontrast-02-hex--set-display-contrast-of-hmc)
                - [2.3.3.1 example set contrast to 7:](#2331-example-set-contrast-to-7)
                - [2.3.3.2 example set contrast to 17:](#2332-example-set-contrast-to-15)
            - [2.3.4 RcpSubSysCmdAdjust 03 hex : run adjust on HMC](#234-rcpsubsyscmdadjust-03-hex--run-adjust-on-hmc)
                - [2.3.4.1 example with timeout + error:](#2341-example-with-timeout--error)
                - [2.3.4.2 example with no error:](#2342-example-with-no-error)
            - [2.3.5 RcpSubSysCmdExitList 04 hex : exit from lists or adjust menues](#235-rcpsubsyscmdexitlist-04-hex)
                - [2.3.5.1 example](#2351-example)
            - [2.3.6 all other RcSubSys-commands [0x05-0xff] : no respond from HMC](#236-all-other-rcsubsys-commands-05-ff-hex--no-respond-from-hmc)
        - [2.4 RCP SET_CMDMODE 22 hex : Set device command-mode](#24-rcp-set_cmdmode-22-hex--set-device-command-mode)
            - [2.4.1 example : set to CLI mode](#241-example--set-to-cli-mode)
            - [2.4.2 example : set to RCP mode - mostly you have to send the command two times](#242-example--set-to-rcp-mode---mostly-you-have-to-send-the-command-two-times)
        - [2.5 RCP GET_MEASUREMENT 03 hex : Get device measurement extended string](#25-rcp-get_measurement-03-hex--get-device-measurement-extended-string)
            - [2.5.1 example with payloadsize=0 @ AMP500_M6  = device with LOG_SERIENNR Startstring : "SN: "  :](#251-example-with-payloadsize0--amp500_m6---device-with-log_seriennr-startstring--sn---)
            - [2.5.2 example with payloadsize=0 @ FS3 Device :](#252-example-with-payloadsize0--fs3-device-)
        - [2.6 RCP GET_LANGUAGE 04 hex : Get device language array + device language](#26-rcp-get_language-04-hex--get-device-language-array--device-language)
            - [2.6.1 example with payloadsize=0 on FS3 Device :](#261-example-with-payloadsize0-on-fs3-device-)
        - [2.7 RCP SET_LANGUAGE 24 hex : Set device device language](#27-rcp-set_language-24-hex--set-device-device-language)
            - [2.7.1 example](#271-example)
        - [2.8 RCP GET_DATETIME 06 hex : Get date + time as unix-timestamp and string](#28-rcp-get_datetime-06-hex--get-date--time-as-unix-timestamp-and-string)
            - [2.8.1 example](#281-example)
        - [2.9 RCP SET_DATETIME 26 hex : Set date + time via unix-timestamp or string](#9-rcp-set_datetime-26-hex--set-date--time-via-unix-timestamp-or-string)
            - [2.9.1 example by unix-timestamp](#291-example-by-unix-timestamp)
            - [2.9.2 example by date + time string](#292-example-by-date--time-string)
        - [2.10 RCP GET_FNNAME 08 hex : Get device calibration curve: NrOfFn,FncIdx and string](#210-rcp-get_fnname-08-hex--get-device-calibration-curve-nroffnfncidx-and-string)
            - [2.10.1 example get active calibration curve in active language](#2101-example-get-active-calibration-curve-in-active-language)
            - [2.10.2 example get active calibration curve in given language](#2102-example-get-active-calibration-curve-in-given-language)
            - [2.10.3 example get different calibration curve in given language](#2103-example-get-different-calibration-curve-in-given-language)
        - [2.11 RCP SET_FN [0x28]: Set device calibration curve by index =1st payload byte](#211-rcp-set_fn-0x28-set-device-calibration-curve-by-index-1st-payload-byte)
            - [2.11.1 example set calibration curve index to ...](#2111-example-set-calibration-curve-index-to-)
            - [2.11.2 example set function to value out of range ...](#2112-example-set-function-to-value-out-of-range-causes-error-message)
        - [2.12 RCP GET_SNNAME 09 hex : Get device sensor name string : NrOfSens,FncIdx and string](#212-rcp-get_snname-09-hex--get-device-sensor-name-string--nrofsensfncidx-and-string)
            - [2.12.1 example get actual sensor in active language](#2121-example-get-actual-sensor-in-active-language)
            - [2.12.2 example get actual sensor in given language](#2122-example-get-actual-sensor-in-given-language)
            - [2.12.3 example get different sensor in given language](#2123-example-get-different-sensor-in-given-language)
        - [2.13 RCP GET_FNARRAY 0A hex : Get device function array of avaliable functions](#213-rcp-get_fnarray-0a-hex--get-device-function-array-of-avaliable-functions)
            - [2.13.1 example](#2131-example)
        - [2.14. RCP GET_SNARRAY 0B hex : Get device sensors array of avaliable sensors](#214-rcp-get_snarray-0b-hex--get-device-sensors-array-of-avaliable-sensors)
            - [2.14.1 example get sensor array in active language](#2141-example-get-sensor-array-in-active-language)
            - [2.14.2 example get sensor array in given language](#2142-example-get-sensor-array-in-given-language)
        - [2.15 RCP GET_DEVICEINFO 0C hex : Get device info structure](#215-rcp-get_deviceinfo-0c-hex--get-device-info-structure)
            - [2.15.1 example](#2151-example)
        - [2.16 GET_LSTIDX 0D hex : Get LstIdx/LstIdxArr m2h-parameters/settings sorted in pLstIdx](#216-get_lstidx-0d-hex--get-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
            - [2.16.1 example : to be documented later](#2161-example--to-be-documented-later)
        - [2.17 SET_LSTIDX 2D hex : set LstIdx/LstIdxArr m2h-parameters/settings sorted in pLstIdx](#217-set_lstidx-2d-hex--set-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
            - [2.17.1 example : to be documented later](#2171-example--to-be-documented-later)
        - [2.18 GET_VARS 0E hex : Get m2h-variable Var or the whole Var-Array via sorted pVars](#218-get_vars-0e-hex--get-m2h-variable-var-or-the-whole-var-array-via-sorted-pvars)
            - [2.18.1 example : to be documented later](#2181-example--to-be-documented-later)
    - [3 CLI Protocol (means Command Line Interface)](#3-cli-protocol-means-command-line-interface)
        - [2.1 CLI checksum calculation](#31-cli-checksum-calculation)
        - [3.2 CLI Ping short '&' without Serialnumber](#32-cli-ping-short--without-serialnumber)
            - [3.2.1 example : hmc2 in CLI-Mode @ Bluetooth and UART](#321-example--hmc2-in-cli-mode--bluetooth-and-uart)
        - [3.3 CLI Command Measure short '&m'](#33-cli-command-measure-short-m)
            - [3.3.1 example @ AMP500_M6  = device with LOG_SERIENNR Startstring : "SN: "](#331-example--amp500_m6---device-with-log_seriennr-startstring--sn--)
        - [3.4 CLI Command Measure long '&M'](#34-cli-command-measure-long-m)
            - [34.1. example @ AMP500_M6  = device with LOG_SERIENNR Startstring : "SN: "](#341-example--amp500_m6---device-with-log_seriennr-startstring--sn--)
    - [4 Table of Contents](#4-table-of-contents)

<!-- /TOC -->