# RCP Protocol (Command Interface) 

**Version : 0.6** - ⚠️ 🚧 draft  

**Date : 04.12.2026**

**RCP protocol version : 1.4** (firmware, see [1.8](#18-rcp-protocol-version))

## History 📜

| Version | Notes                         | Date       |
|---------|-------------------------------|------------|
|  0.1    | first release - ⚠️ 🚧 draft  | 09.06.2026 |
|  0.2    | frame rules (1.2.1); GET_FNARRAY, GET_SNARRAY (new format), GET_DEVICEINFO (current structure, sub-commands), GET/SET_LSTIDX, GET_VARS documented; SET_FN error; new admin commands for calibration curves and sensors 0F, 10, 30, 11, 31, 32 (2.19 - 2.24) | 01.12.2026 |
|  0.3    | RCP protocol version 1.0 (1.8); new commands GET_RCPVERSION 07 (2.25) and GET_LCDBUFFER 12 (2.26) | 02.12.2026 |
|  0.4    | RCP protocol version 1.1: GET_LCDBUFFER snapshot flag (2.26), new commands GET_KEYS 13 (2.27) and SET_KEYS 33 (2.28) - remote keys | 03.12.2026 |
|  0.5    | RCP protocol version 1.2 and 1.3 (1.8); new log commands GET_LOGINFO 14 (2.29), GET_LOGREC 15 (2.30), SET_LOGDEL 34 (2.31), SET_LOGCLEAR 35 (2.32) | 03.12.2026 |
|  0.6    | RCP protocol version 1.4 (1.8): GET_LCDBUFFER whole buffer in one frame (2.26.5, 2.26.6), frame rule for answers > 251 bytes (1.2.1), GET_LOGINFO erase fields (2.29), new SET_LOGERASE 36 (2.33) | 04.12.2026 |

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
- ✅ send after action (auto-send / "Online Senden") - replacement for Log; since protocol 1.3 the measurements are stored in the logs in RCP mode and no ```&M``` is sent
- ✅ get and set date + time (seconds since 1970 : [see unixtimestamp](https://www.unixtimestamp.com))
- ✅ get and set date + time by string (formating as with "&d" command "yy.mm.dd HH:MM:SS")
- ✅ get and set display menu language
- ✅ get battery / accumulator charge condition in 25% steps
- ✅ remote Power Up - works on Uart only
- ✅ remote Power Down - works on Uart only
- ✅ read / write calibration curves and sensor curves, names and factory default - admin mode only, self-describing (2.19 - 2.24)
- ✅ get the RCP protocol version (2.25)
- ✅ read the display content (LCD buffer, screenshot), optional snapshot without tearing, whole buffer in one frame over USB/UART (2.26)
- ✅ remote keys: press, long press, hold and release every key (2.27, 2.28)
- ✅ read the logs (manual and auto log) self-describing, delete a series, clear the logs (2.29 - 2.32), erase the log area with FF (2.33)

## Future Commands 🔮>_
- ❌ starting of measurement (i.e. BMA)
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

### 1.2.1 Frame rules

| rule                       | description                                                                          |
|----------------------------|--------------------------------------------------------------------------------------|
| max. payload               | 251 bytes (RX/TX buffer 256 bytes - 5 bytes overhead); a request with a larger length is dropped. Exception (protocol 1.4): the answer of [GET_LCDBUFFER ```[FF]```](#2265-example-whole-buffer-in-one-frame--sg2-protocol-14) is longer (up to 1606 bytes payload) - a host must accept the full 16 bit length for it |
| timeout                    | a frame is dropped if no byte is received for 500 ms                                 |
| checksum error             | the frame is dropped, no answer                                                      |
| one request at a time      | send the next request after the IND/ERR of the previous one (frames sent back-to-back are processed one after another since 01.12.2026) |
| wrong payload size         | most commands answer only with the CNF (or nothing) - no IND/ERR                     |
| unknown command            | no answer (debug firmware: echo of the request as IND)                               |
| answer sequence            | ```REQ``` -> ```CNF``` -> ```IND``` (result) or ```ERR``` (error)                    |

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

## 1.8 RCP protocol version

Since 02.12.2026 the firmware has a protocol version ```[major, minor]```, read with [GET_RCPVERSION](#225-get_rcpversion-07-hex--get-the-rcp-protocol-version) ```07```.

| part  | is incremented for                                                                                   |
|-------|------------------------------------------------------------------------------------------------------|
| major | incompatible change: frame format, changed payload or meaning of an existing command                 |
| minor | compatible extension: new command, new sub-command, new fields appended at the end of a payload      |

- older firmware has no protocol version and does not answer ```07``` (no CNF): a host treats the timeout as "older than 1.0"
- a host should accept a higher minor version (only additions) and refuse or warn on another major version
- this document (version 0.6) and the protocol version are numbered separately

| RCP protocol version | Firmware date | Changes                                                                                          |
|----------------------|---------------|--------------------------------------------------------------------------------------------------|
| 1.0                  | 02.12.2026    | first numbered version: all commands of chapter 2 incl. 0F, 10, 30, 11, 31, 32 and the new GET_RCPVERSION 07, GET_LCDBUFFER 12 |
| 1.1                  | 03.12.2026    | GET_LCDBUFFER ```[page, flags]``` with snapshot flag, info flags bit 1; new GET_KEYS 13, SET_KEYS 33 (remote keys) |
| 1.2                  | 03.12.2026    | GET_MEASUREMENT: ERR ```[01]``` while there is no valid measurement (menu open, measurement starting): retry later; SET_FN: ERR for an index ≥ NrOfFn |
| 1.3                  | 03.12.2026    | new GET_LOGINFO 14, GET_LOGREC 15, SET_LOGDEL 34, SET_LOGCLEAR 35 (logs); auto-send in RCP mode stores the measurements in the logs, no ```&M``` |
| 1.4                  | 04.12.2026    | GET_LCDBUFFER ```[FF]```: whole display buffer in one frame (USB/UART only, info flags bit 2); GET_LOGINFO: flags bit 3 + erase left (30 bytes); new SET_LOGERASE 36 |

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
| ```07```  | GET_RCPVERSION          | get the RCP protocol version              | [2.25](#225-get_rcpversion-07-hex--get-the-rcp-protocol-version)
| ```06```  | GET_DATETIME           | get date+time as unix-timestamp and string | [2.8](#28-rcp-get_datetime-06-hex--get-date--time-as-unix-timestamp-and-string)
| ```26```  | SET_DATETIME           | set date+time as unix-timestamp or string  | [2.9](#29-rcp-set_datetime-26-hex--set-date--time-via-unix-timestamp-or-string)
| ```08```  | GET_FNNAME             | get device calibration curve               | [2.10](#210-rcp-get_fnname-08-hex--get-device-calibration-curve-nroffnfncidx-and-string)
| ```28```  | SET_FN                 | set device calibration curve by index      | [2.11](#211-rcp-set_fn-0x28-set-device-calibration-curve-by-index-1st-payload-byte)
| ```09```  | GET_SNNAME             |  Get device sensor name                    | [2.12](#212-rcp-get_snname-09-hex--get-device-sensor-name-string--nrofsensfncidx-and-string)
| ```0A```  | GET_FNARRAY            | get array of avaliable functions           | [2.13](#213-rcp-get_fnarray-0a-hex--get-device-function-array-of-avaliable-functions)
| ```0B```  | GET_SNARRAY             | get array of avaliable sensors            | [2.14](#214-rcp-get_snarray-0b-hex--get-device-sensors-array-of-avaliable-sensors)
| ```0C```  | GET_DEVICEINFO          | get device info structure                 | [2.15](#215-rcp-get_deviceinfo-0c-hex--get-device-info-structure)
| ```0D```  | GET_LSTIDX              | get m2h-parameters/settings               | [2.16](#216-get_lstidx-0d-hex--get-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
| ```2D```  | SET_LSTIDX              | set m2h-parameters/settings               | [2.17](#217-set_lstidx-2d-hex--set-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
| ```0E```  | GET_VARS                | get m2h-variables or array                | [2.18](#218-get_vars-0e-hex--get-m2h-variable-var-or-the-whole-var-array-via-sorted-pvars)
| ```0F```  | GET_FNDESC              | 🔒 describe a calibration curve / sensor  | [2.19](#219-get_fndesc-0f-hex--describe-a-calibration-curve-or-sensor-admin)
| ```10```  | GET_FNCURVE             | 🔒 get points of a sub-curve              | [2.20](#220-get_fncurve-10-hex--get-the-points-of-a-sub-curve-admin)
| ```30```  | SET_FNCURVE             | 🔒 set points of a sub-curve              | [2.21](#221-set_fncurve-30-hex--set-the-points-of-a-sub-curve-admin)
| ```11```  | GET_FNTEXT              | 🔒 get name of curve / sensor per language | [2.22](#222-get_fntext-11-hex--get-the-name-of-a-calibration-curve-or-sensor-admin)
| ```31```  | SET_FNTEXT              | 🔒 set name of curve / sensor per language | [2.23](#223-set_fntext-31-hex--set-the-name-of-a-calibration-curve-or-sensor-admin)
| ```32```  | SET_FNDEFAULT           | 🔒 restore factory curves                 | [2.24](#224-set_fndefault-32-hex--restore-the-factory-curves-admin)
| ```12```  | GET_LCDBUFFER           | read the display content (LCD buffer)     | [2.26](#226-get_lcdbuffer-12-hex--read-the-display-content-lcd-buffer)
| ```13```  | GET_KEYS                | get the keys, their roles and state       | [2.27](#227-get_keys-13-hex--get-the-keys-their-roles-and-state)
| ```33```  | SET_KEYS                | press, hold or release keys remotely      | [2.28](#228-set_keys-33-hex--press-hold-or-release-keys-remotely)
| ```14```  | GET_LOGINFO             | get the state of the logs                 | [2.29](#229-get_loginfo-14-hex--get-the-state-of-the-logs)
| ```15```  | GET_LOGREC              | read the log records                      | [2.30](#230-get_logrec-15-hex--read-the-log-records)
| ```34```  | SET_LOGDEL              | delete a series or a record               | [2.31](#231-set_logdel-34-hex--delete-a-series-or-a-record)
| ```35```  | SET_LOGCLEAR            | clear a log                               | [2.32](#232-set_logclear-35-hex--clear-a-log)
| ```36```  | SET_LOGERASE            | erase the log area (fill with FF)         | [2.33](#233-set_logerase-36-hex--erase-the-log-area-fill-with-ff)

🔒 = admin mode only (menu admin level 2), see [2.19](#219-get_fndesc-0f-hex--describe-a-calibration-curve-or-sensor-admin)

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

### 2.4.2 example : set to RCP mode - mostly you have to send the command two times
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
xx:xx:xx.xxx -> 01 28 01 00 32 1A
                [RCP_START + SET_FN_REQ + payloadsize + payload (index 50) + CS]

xx:xx:xx.xxx <- 01 68 00 00 69
                [RCP_START + SET_FN_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 E8 01 00 00 E8
                [RCP_START + SET_FN_ERR + payloadsize + payload + CS]
```
- the ERR payload is the **active** (unchanged) calibration curve index, here 0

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
IND payload : ```[NrOfFn, active FncIdx, n, n x function index]``` - only the functions that can be selected (valid for the active sensor and the admin level), ERR ```[NrOfFn, FncIdx, 0]``` if there is none  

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
    | ```1B```                         | NrOfFn = 27                       | number of calibration curves             |
    | ```14```                         | FncIdx = 20                       | active calibration curve                 |
    | ```1B```                         | n = 27                            | number of selectable calibration curves  |
    | ```00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12 13 14 15 16 17 18 19 1A``` | n bytes  | = indices of the selectable calibration curves |
    | **end  RCP payload part**        |
    | ```9A```                         | RCP checksum                      | [see](#13-rcp-checksum)

## 2.14 RCP GET_SNARRAY ```0B``` (hex) : Get device sensors array of avaliable sensors
⚠️ new format since 01.12.2026 (before: a copy of GET_FNARRAY with a stack overflow on the device)

IND payload : ```[NrOfSens, active sensor, n, n x sensor index]``` - sensor indices 0..NrOfSens-1 (FNNAME index = NrOfFn + sensor), ERR ```[NrOfSens, sensor, 0]``` if there is none

### 2.14.1 example @ SG2 (4 sensors, sensor 2 active)
```
xx:xx:xx.xxx -> 01 0B 00 00 0A
                [RCP_START + GET_SNARRAY_REQ + payloadsize + CS]

xx:xx:xx.xxx <- 01 4B 00 00 4A
                [RCP_START + GET_SNARRAY_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 8B 07 00 04 02 04 00 01 02 03 8F
                [RCP_START + GET_SNARRAY_IND + payloadsize + payload + CS]
```

- explanation of response GET_SNARRAY_IND :
    
    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```8B```                         | GET_SNARRAY_IND                   |                                          |
    | ```07 00```                      | payloadsize (LSB first) = 7       | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```04```                         | NrOfSens = 4                      |                                          |
    | ```02```                         | active sensor = 2                 | 0..NrOfSens-1                            |
    | ```04```                         | n = 4                             | number of avaliable sensors              |
    | ```00 01 02 03```                | n bytes                           | = indices of the avaliable sensors       |
    | **end  RCP payload part**        |
    | ```8F```                         | RCP checksum                      | [see](#13-rcp-checksum)

## 2.15 RCP GET_DEVICEINFO ```0C``` (hex) : Get device info structure 
- without payload : device info structure (2.15.1)
- with 1 byte payload : sub-command (2.15.2), the CNF then contains the sub-command (1 byte)

**current structure (99 bytes, firmware since 11.2026)** :

| offset | size | name                  | description                                                    |
|--------|------|-----------------------|----------------------------------------------------------------|
| 0      | 8    | Revision              | m2h revision string, zero terminated (i.e. "  3.000")         |
| 8      | 17   | SerialNr              | serial number string, zero terminated                          |
| 25     | 1    | McuSignaturChar       | [see](#14-one-byte-mcu-signature)                              |
| 26     | 4    | DeviceSerialCrc32     | device ID, 32 bit LE (CRC32 of the production signature row)   |
| 30     | 16   | GitHashStr            | git hash string (may be empty)                                 |
| 46     | 32   | sName                 | m2h project name (may be empty)                                |
| 78     | 1    | sNrOfLanguages        |                                                                |
| 79     | 1    | dLanguage             | active language index                                          |
| 80     | 1    | sNrOfCheckFunctions   |                                                                |
| 81     | 1    | sNrOfFunctions        | number of calibration curves                                   |
| 82     | 1    | dFunction             | active calibration curve                                       |
| 83     | 1    | sNrOfSensors          |                                                                |
| 84     | 1    | dSensor               | NrOfFunctions + active sensor                                  |
| 85     | 1    | sMaxNrOfFncs          | sub-curves per calibration curve                               |
| 86     | 1    | sMaxNrOfSens          | sub-curves per sensor                                          |
| 87     | 1    | sMaxOfModes           |                                                                |
| 88     | 1    | dUserLevel            | menu admin level 0, 1, 2 (2 = admin, needed for 2.19 - 2.24)   |
| 89     | 1    | IsAdmin               | admin level from power up (2 = admin key combination)          |
| 90     | 1    | BTStatus              | [see](#15-btstatus)                                            |
| 91     | 1    | BatteryPercent        | 0..100 %                                                       |
| 92     | 2    | BatterymV             | int16 LE, battery voltage in mV                                |
| 94     | 1    | ContrastMin           | display contrast min.                                          |
| 95     | 1    | ContrastMax           | display contrast max.                                          |
| 96     | 1    | ContrastDef           | display contrast default                                       |
| 97     | 1    | Contrast              | display contrast                                               |
| 98     | 1    | HMCGen                | m2h revision as one byte, i.e. ```30``` = HMC30                |

### 2.15.1 example - ⚠️ older firmware (06.2026, 96 bytes, the table below differs from the current structure above)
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

### 2.15.2 sub-commands

| sub-command (hex) | name                       | IND payload                                              |
|-------------------|----------------------------|----------------------------------------------------------|
| ```03```          | RcpSubDevInfoCmdContrast   | ```[03, max, actual, default, min]``` display contrast   |
| ```04```          | RcpSubDevInfoGetMenuState  | ```[04, menu states...]``` (internal menu state machine)  |
| other             |                            | ERR ```[sub-command]```                                  |

- example contrast
```
xx:xx:xx.xxx -> 01 0C 01 00 03 0F
                [RCP_START + GET_DEVICEINFO_REQ + payloadsize + sub-command + CS]

xx:xx:xx.xxx <- 01 4C 01 00 03 4F
                [RCP_START + GET_DEVICEINFO_CNF + payloadsize + sub-command + CS]

xx:xx:xx.xxx <- 01 8C 05 00 03 <max> <actual> <default> <min> <CS>
                [RCP_START + GET_DEVICEINFO_IND + payloadsize + payload + CS]
```
- example unknown sub-command
```
xx:xx:xx.xxx -> 01 0C 01 00 09 05
xx:xx:xx.xxx <- 01 4C 01 00 09 45
                [GET_DEVICEINFO_CNF + sub-command]
xx:xx:xx.xxx <- 01 CC 01 00 09 C5
                [GET_DEVICEINFO_ERR + sub-command]
```

## 2.16 GET_LSTIDX ```0D``` (hex) : Get LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx

| request payload        | IND payload                                          | ERR                      |
|------------------------|------------------------------------------------------|--------------------------|
| none                   | ```[n, LstIdx[0] .. LstIdx[n-1]]``` (1 byte each)    |                          |
| ```[index]```          | ```[LstIdx[index]]```                                | index >= n : no payload  |

- the order is the one of pLstIdx (firmware/m2h specific), list indices are 8 bit

### 2.16.1 example
```
xx:xx:xx.xxx -> 01 0D 01 00 02 0F
                [RCP_START + GET_LSTIDX_REQ + payloadsize + index (2) + CS]

xx:xx:xx.xxx <- 01 4D 00 00 4C
                [RCP_START + GET_LSTIDX_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 8D 01 00 <value> <CS>
                [RCP_START + GET_LSTIDX_IND + payloadsize + payload + CS]
```

## 2.17 SET_LSTIDX ```2D``` (hex) : set LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx
the 1st byte contains the index and 2nd byte contains the value; the value is saved to the EEPROM  
⚠️ the value is **not** range checked (an invalid value gives an invalid menu list index)

| request payload        | IND payload          | ERR                                  |
|------------------------|----------------------|--------------------------------------|
| ```[index, value]```   | ```[index, value]``` | index >= n : no payload              |

### 2.17.1 example
```
xx:xx:xx.xxx -> 01 2D 02 00 02 0D 21
                [RCP_START + SET_LSTIDX_REQ + payloadsize + index (2) + value (0D) + CS]

xx:xx:xx.xxx <- 01 6D 00 00 6C
                [RCP_START + SET_LSTIDX_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 AD 02 00 02 0D A1
                [RCP_START + SET_LSTIDX_IND + payloadsize + payload + CS]
```

## 2.18 GET_VARS ```0E``` (hex) : Get m2h-variable Var or the whole Var-Array via sorted pVars
or only a single value if payload-size = 1

| request payload        | IND payload                                          | ERR                      |
|------------------------|------------------------------------------------------|--------------------------|
| none                   | ```[n, Var[0] .. Var[n-1]]``` (int16 LE each)        |                          |
| ```[index]```          | ```[index, Var[index]]``` (int16 LE)                 | index >= n : no payload  |

- the order is the one of pVars (firmware/m2h specific); ⚠️ the whole array can be bigger than one Bluetooth packet (243 bytes)

### 2.18.1 example
```
xx:xx:xx.xxx -> 01 0E 01 00 00 0E
                [RCP_START + GET_VARS_REQ + payloadsize + index (0) + CS]

xx:xx:xx.xxx <- 01 4E 00 00 4F
                [RCP_START + GET_VARS_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 8E 03 00 00 <Var LSB> <Var MSB> <CS>
                [RCP_START + GET_VARS_IND + payloadsize + payload + CS]
```

## 2.19 GET_FNDESC ```0F``` (hex) : describe a calibration curve or sensor (admin)

**Common rules for the commands 2.19 - 2.24** (since 01.12.2026) :

- 🔒 only in admin mode: menu admin level 2 (= ```dUserLevel``` in [GET_DEVICEINFO](#215-rcp-get_deviceinfo-0c-hex--get-device-info-structure)), otherwise ERR code 1
- self-describing: a host needs no knowledge of the device (m2h), everything is read with GET_FNDESC
- every request starts with ```[kind, index]```:

    | kind | meaning                                  | index                |
    |------|------------------------------------------|----------------------|
    | 0    | calibration curve (m2h ```Function:```)  | 0 .. NrOfFn-1        |
    | 1    | sensor (m2h ```Sensor:```)               | 0 .. NrOfSens-1      |

- every IND starts with ```[kind, index]```, every ERR is ```[kind, index, error code, detail]``` (4 bytes)
- wrong payload size: only the CNF, no IND/ERR
- a calibration curve / sensor consists of **sub-curves** (i.e. ```Humid```, ```Tcorrection```, ```Error```, ```Tcorrection2``` for a calibration curve, ```Offs```, ```Steigung```, ```Volt```, ```Temp```, ```Temp2``` for a sensor). Which sub-curves exist depends on the device and on the **mode** of the calibration curve.
- a sub-curve is a list of points (x, y), stored as raw **fixed point int16 LE** values: value = raw / 2^binary point (```Bpnt```), i.e. x raw 20480 with x Bpnt 12 = 5.000. Sgn bit 0 = x unsigned, bit 1 = y unsigned (uint16 instead of int16). The points are sorted by x descending; between the points the device interpolates linearly, outside of them y stays constant.
- the y of the ```Error``` sub-curve holds valid bits (vGray, vBlink, ... shifted by the y Bpnt)
- sensors: if an external sensor (sensor EEPROM) is connected, all sensor indices read/write its data (```ext``` = 1), like the curve editor of the device menu

**error codes** :

| code | name                | meaning                                                                    | detail                 |
|------|---------------------|----------------------------------------------------------------------------|------------------------|
| 1    | RcpFnErrNotAdmin    | device not in admin mode                                                    | actual admin level     |
| 2    | RcpFnErrIndex       | kind or index out of range                                                  | 0                      |
| 3    | RcpFnErrCurve       | sub-curve does not exist for the mode of this calibration curve / sensor    | sub-curve              |
| 4    | RcpFnErrLayout      | EEPROM layout does not match the firmware (firmware / m2h mismatch)         | sub-curve              |
| 5    | RcpFnErrPoints      | number of points 0 or > max. points                                         | max. points            |
| 6    | RcpFnErrXOrder      | x values not unique or x = limit value (int16: 32767 / -32768)              | point                  |
| 7    | RcpFnErrWrite       | read back after writing differs                                             | sub-curve              |
| 8    | RcpFnErrLanguage    | language index >= number of languages                                       | number of languages    |
| 9    | RcpFnErrText        | text too long                                                               | text size              |
| 10   | RcpFnErrNotSupp     | not supported (factory default of an external sensor)                       | 0                      |
| 11   | RcpFnErrOverflow    | answer does not fit into one frame                                          | sub-curve              |

**request** : ```[kind, index]```  
**IND** : ```[kind, index, count, mode, admin, active, ext, languages, textsize, s, sensors (s bytes), c, c x sub-curve entry]```

| field      | size  | description                                                                         |
|------------|-------|-------------------------------------------------------------------------------------|
| count      | 1     | NrOfFn (kind 0) / NrOfSens (kind 1)                                                 |
| mode       | 1     | mode of the calibration curve / sensor                                              |
| admin      | 1     | admin level needed to edit it in the device menu (m2h ```Administrator```)         |
| active     | 1     | 1 = this is the selected calibration curve / sensor                                 |
| ext        | 1     | 1 = sensor data of a connected external sensor                                      |
| languages  | 1     | number of languages (for 2.22 / 2.23)                                               |
| textsize   | 1     | size of a name in bytes incl. zero termination (for 2.22 / 2.23)                    |
| s          | 1     | number of assigned sensors (kind 0), 0 for kind 1                                   |
| sensors    | s     | sensor indices (0..NrOfSens-1) that can be used with this calibration curve         |
| c          | 1     | number of sub-curves                                                                |

sub-curve entry (8 bytes + name) :

| field       | size  | description                                                                    |
|-------------|-------|--------------------------------------------------------------------------------|
| curve       | 1     | sub-curve number, used in 2.20 / 2.21                                          |
| max         | 1     | max. number of points                                                          |
| n           | 1     | actual number of points                                                        |
| Sgn         | 2     | LE, bit 0 = x unsigned, bit 1 = y unsigned                                     |
| x Bpnt      | 1     | binary point of x                                                              |
| y Bpnt      | 1     | binary point of y                                                              |
| name length | 1     |                                                                                |
| name        | n     | sub-curve name, ASCII, not zero terminated                                     |

### 2.19.1 example @ SG2 calibration curve 0
```
xx:xx:xx.xxx -> 01 0F 02 00 00 00 0C
                [RCP_START + GET_FNDESC_REQ + payloadsize + kind (0) + index (0) + CS]

xx:xx:xx.xxx <- 01 4F 00 00 4E
                [RCP_START + GET_FNDESC_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 8F 4E 00 00 00 0B 00 00 01 00 0A 16 02 01 02 04 00 08 08
                00 00 0C 07 05 48 75 6D 69 64 01 05 03 00 00 07 0C 0B 54 63
                6F 72 72 65 63 74 69 6F 6E 02 03 03 00 00 07 07 05 45 72 72
                6F 72 03 08 08 00 00 07 0C 0C 54 63 6F 72 72 65 63 74 69 6F
                6E 32 EE
                [RCP_START + GET_FNDESC_IND + payloadsize + payload + CS]
```
- explanation of response GET_FNDESC_IND :

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```8F```                         | GET_FNDESC_IND                    |                                          |
    | ```4E 00```                      | payloadsize (LSB first) = 78      | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```00 00```                      | kind 0, index 0                   | calibration curve 0                      |
    | ```0B```                         | count = 11                        | NrOfFn                                   |
    | ```00```                         | mode = 0                          |                                          |
    | ```00```                         | admin = 0                         | editable by every user in the menu       |
    | ```01```                         | active = 1                        | selected calibration curve               |
    | ```00```                         | ext = 0                           |                                          |
    | ```0A```                         | languages = 10                    |                                          |
    | ```16```                         | textsize = 22                     |                                          |
    | ```02 01 02```                   | 2 sensors : 1, 2                  | m2h ```Sensor: 2 3``` (counted from 1)   |
    | ```04```                         | 4 sub-curves                      |                                          |
    | ```00 08 08 00 00 0C 07 05 "Humid"``` | curve 0, max 8, n 8, Sgn 0, x Bpnt 12, y Bpnt 7 | x = Volt, y = moisture |
    | ```01 05 03 00 00 07 0C 0B "Tcorrection"``` | curve 1, max 5, n 3, Sgn 0, x Bpnt 7, y Bpnt 12 | x = temperature, y = factor |
    | ```02 03 03 00 00 07 07 05 "Error"``` | curve 2, max 3, n 3, Sgn 0, x Bpnt 7, y Bpnt 7 | y = valid bits |
    | ```03 08 08 00 00 07 0C 0C "Tcorrection2"``` | curve 3, max 8, n 8, Sgn 0, x Bpnt 7, y Bpnt 12 | |
    | **end  RCP payload part**        |
    | ```EE```                         | RCP checksum                      | [see](#13-rcp-checksum)

### 2.19.2 example not in admin mode
```
xx:xx:xx.xxx -> 01 0F 02 00 00 00 0C
xx:xx:xx.xxx <- 01 4F 00 00 4E
xx:xx:xx.xxx <- 01 CF 04 00 00 00 01 00 CB
                [RCP_START + GET_FNDESC_ERR + payloadsize + kind + index + error (1 = not admin) + detail (level 0) + CS]
```

## 2.20 GET_FNCURVE ```10``` (hex) : get the points of a sub-curve (admin)

**request** : ```[kind, index, curve]```  
**IND** : ```[kind, index, curve, Sgn (2 bytes LE), max, n, n x (x int16 LE, y int16 LE)]``` - points sorted by x descending

### 2.20.1 example @ SG2 calibration curve 0, sub-curve 1 (Tcorrection)
```
xx:xx:xx.xxx -> 01 10 03 00 00 00 01 13
                [RCP_START + GET_FNCURVE_REQ + payloadsize + kind (0) + index (0) + curve (1) + CS]

xx:xx:xx.xxx <- 01 50 00 00 51
                [RCP_START + GET_FNCURVE_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 90 13 00 00 00 01 00 00 05 03 00 1E 33 0B 80 0B 00 10 00 F6 D7 13 0A
                [RCP_START + GET_FNCURVE_IND + payloadsize + payload + CS]
```
- explanation of response GET_FNCURVE_IND (x Bpnt 7, y Bpnt 12 from GET_FNDESC) :

    | data (string marked by "")       | function                          | additional note                          |
    |----------------------------------|-----------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)    | [see](#12-rcp-structure)                 |
    | ```90```                         | GET_FNCURVE_IND                   |                                          |
    | ```13 00```                      | payloadsize (LSB first) = 19      | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```00 00 01```                   | kind 0, index 0, curve 1          |                                          |
    | ```00 00```                      | Sgn = 0                           | x and y signed                           |
    | ```05```                         | max = 5                           |                                          |
    | ```03```                         | n = 3                             |                                          |
    | ```00 1E 33 0B```                | x = 7680, y = 2867                | = 60.0 °C, 0.700                         |
    | ```80 0B 00 10```                | x = 2944, y = 4096                | = 23.0 °C, 1.000                         |
    | ```00 F6 D7 13```                | x = -2560, y = 5079               | = -20.0 °C, 1.240                        |
    | **end  RCP payload part**        |
    | ```0A```                         | RCP checksum                      | [see](#13-rcp-checksum)

## 2.21 SET_FNCURVE ```30``` (hex) : set the points of a sub-curve (admin)

**request** : ```[kind, index, curve, n, n x (x int16 LE, y int16 LE)]``` - 1 <= n <= max, the points in any order  
**IND** : like [GET_FNCURVE](#220-get_fncurve-10-hex--get-the-points-of-a-sub-curve-admin), read back from the EEPROM after writing

- the device sorts the points by x, the x values must be unique and must not be the limit values (int16: 32767 and -32768) - otherwise ERR 6
- Sgn of the sub-curve can not be changed
- the new values are used at once if this calibration curve / sensor is active (the measurement is restarted)

### 2.21.1 example @ SG2 calibration curve 0, sub-curve 1 (same points, other order)
```
xx:xx:xx.xxx -> 01 30 10 00 00 00 01 03 00 F6 D7 13 00 1E 33 0B 80 0B 00 10 AC
                [RCP_START + SET_FNCURVE_REQ + payloadsize + kind + index + curve + n (3) + 3 points + CS]

xx:xx:xx.xxx <- 01 70 00 00 71
                [RCP_START + SET_FNCURVE_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 B0 13 00 00 00 01 00 00 05 03 00 1E 33 0B 80 0B 00 10 00 F6 D7 13 2A
                [RCP_START + SET_FNCURVE_IND + payloadsize + payload (sorted) + CS]
```

### 2.21.2 example two points with the same x
```
xx:xx:xx.xxx -> 01 30 0C 00 00 00 01 02 64 00 01 00 64 00 02 00 3D
                [RCP_START + SET_FNCURVE_REQ + payloadsize + kind + index + curve + n (2) + (100, 1) (100, 2) + CS]

xx:xx:xx.xxx <- 01 70 00 00 71
                [RCP_START + SET_FNCURVE_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 F0 04 00 00 00 06 01 F2
                [RCP_START + SET_FNCURVE_ERR + payloadsize + kind + index + error (6 = x order) + point (1) + CS]
```

## 2.22 GET_FNTEXT ```11``` (hex) : get the name of a calibration curve or sensor (admin)

**request** : ```[kind, index, language]```  
**IND** : ```[kind, index, language, size, name (size bytes)]``` - the stored name element, zero terminated and filled up with zeros (display character set, i.e. ```FC``` = 'ü')

### 2.22.1 example @ SG2 calibration curve 0 in english
```
xx:xx:xx.xxx -> 01 11 03 00 00 00 01 12
                [RCP_START + GET_FNTEXT_REQ + payloadsize + kind (0) + index (0) + language (1) + CS]

xx:xx:xx.xxx <- 01 51 00 00 50
                [RCP_START + GET_FNTEXT_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 91 1A 00 00 00 01 16 31 20 42 75 6C 6B 20 6D 61 74 65 72 69 61 6C
                00 00 00 00 00 00 00 97
                [RCP_START + GET_FNTEXT_IND + payloadsize + kind + index + language
                 + size (22) + "1 Bulk material" + 7 x 00 + CS]
```

## 2.23 SET_FNTEXT ```31``` (hex) : set the name of a calibration curve or sensor (admin)

**request** : ```[kind, index, language, name (1 .. size bytes)]``` - the device fills up with zeros, the last byte of the element must stay 0 (max. size-1 characters), an empty name is stored as " "  
**IND** : like [GET_FNTEXT](#222-get_fntext-11-hex--get-the-name-of-a-calibration-curve-or-sensor-admin), read back after writing

### 2.23.1 example @ SG2 calibration curve 0 in english
```
xx:xx:xx.xxx -> 01 31 12 00 00 00 01 31 20 42 75 6C 6B 20 6D 61 74 65 72 69 61 6C 29
                [RCP_START + SET_FNTEXT_REQ + payloadsize + kind + index + language + "1 Bulk material" + CS]

xx:xx:xx.xxx <- 01 71 00 00 70
                [RCP_START + SET_FNTEXT_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 B1 1A 00 00 00 01 16 31 20 42 75 6C 6B 20 6D 61 74 65 72 69 61 6C
                00 00 00 00 00 00 00 B7
                [RCP_START + SET_FNTEXT_IND + payloadsize + payload + CS]
```

## 2.24 SET_FNDEFAULT ```32``` (hex) : restore the factory curves (admin)

**request** : ```[kind, index]```  
**IND** : ```[kind, index]```

- all sub-curves of the calibration curve / sensor are copied back from the factory copy (like "default" in the device menu), the names are not changed
- external sensor: ERR 10 (not supported)

### 2.24.1 example calibration curve 8
```
xx:xx:xx.xxx -> 01 32 02 00 00 08 39
                [RCP_START + SET_FNDEFAULT_REQ + payloadsize + kind (0) + index (8) + CS]

xx:xx:xx.xxx <- 01 72 00 00 73
                [RCP_START + SET_FNDEFAULT_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 B2 02 00 00 08 B9
                [RCP_START + SET_FNDEFAULT_IND + payloadsize + kind + index + CS]
```

### 2.24.2 example external sensor
```
xx:xx:xx.xxx -> 01 32 02 00 01 00 30
                [RCP_START + SET_FNDEFAULT_REQ + payloadsize + kind (1) + index (0) + CS]

xx:xx:xx.xxx <- 01 72 00 00 73
                [RCP_START + SET_FNDEFAULT_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 F2 04 00 01 00 0A 00 FC
                [RCP_START + SET_FNDEFAULT_ERR + payloadsize + kind + index + error (10 = not supported) + 0 + CS]
```

## 2.25 GET_RCPVERSION ```07``` (hex) : get the RCP protocol version

**request** : no payload  
**IND** : ```[major, minor]```

- see [1.8](#18-rcp-protocol-version) for the meaning of major and minor
- a request with payload is not answered
- firmware before 02.12.2026 does not answer at all (no CNF) -> protocol version "older than 1.0"

### 2.25.1 example
```
xx:xx:xx.xxx -> 01 07 00 00 06
                [RCP_START + GET_RCPVERSION_REQ + payloadsize + CS]

xx:xx:xx.xxx <- 01 47 00 00 46
                [RCP_START + GET_RCPVERSION_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 87 02 00 01 01 84
                [RCP_START + GET_RCPVERSION_IND + payloadsize + major (1) + minor (1) + CS]
```

| bytes (hex)  | content           | value                                  |
|--------------|-------------------|----------------------------------------|
| ```01```     | major             | = 1                                    |
| ```01```     | minor             | = 1  -> RCP protocol version 1.1       |

## 2.26 GET_LCDBUFFER ```12``` (hex) : read the display content (LCD buffer)

The display content is read page by page (one page = 8 pixel rows), so every answer fits into one frame (and into one BLE packet). Since protocol 1.4 a wired interface (USB, UART) can read the whole buffer in one frame with ```[FF]``` (fast updates, 2.26.5).

**request** : no payload -> **IND** : ```[width, height, pages, LCDType, flags]```  
**request** : ```[page]``` -> **IND** : ```[page, width bytes]```  
**request** : ```[page, flags]``` (protocol 1.1) -> **IND** : ```[page, width bytes]```  
**request** : ```[FF]``` (protocol 1.4, USB/UART only) -> **IND** : ```[FF, width, height, pages, LCDType, flags, pages * width bytes]```  
**ERR** : ```[page]``` if page >= pages (also ```[FF]``` over BLE or on firmware < 1.4)

| field    | description                                                                                       |
|----------|---------------------------------------------------------------------------------------------------|
| width    | pixels per row = bytes per page (128 or 160)                                                      |
| height   | pixel rows (64 or 80)                                                                             |
| pages    | height / 8 (8 or 10)                                                                              |
| LCDType  | 0 = Xiamen GDC12864L (ST7565R), 1 = Batron BTHQ128064 (ST7565R), 2 = Bocen BG16080 (ST75263S)     |
| flags    | bit 0 = display rotated by 180° (the buffer holds the rotated picture), bit 1 = snapshot flag supported (protocol 1.1), bit 2 = ```[FF]``` (whole buffer) works on **this** interface (protocol 1.4: set on USB/UART, not on BLE), other bits 0 |

- page data: byte x = column x (0 = left), bit n = pixel row ```8 * page + n``` (bit 0 = top row of the page), 1 = pixel set (dark)
- pixel (x, y) = ```(page[y / 8].data[x] >> (y % 8)) & 1```
- read pages 0 .. pages-1 one after another; with ```[page]``` the picture can change between two pages (screen tearing)
- request flags (protocol 1.1): bit 0 = snapshot, other bits reserved (send 0). With the snapshot bit page 0 copies the whole display buffer into a snapshot buffer, pages 1 .. pages-1 are read from this copy, so all pages show the same picture. The display keeps running (it is not frozen). The copy is taken between two drawing steps, never from a half-drawn screen. Always start with page 0; a page > 0 without an earlier snapshot takes a new one
- firmware with protocol 1.0 does not answer ```[page, flags]```: check [GET_RCPVERSION](#225-get_rcpversion-07-hex--get-the-rcp-protocol-version) (≥ 1.1) or info flags bit 1 first
- not admin-only
- only available on devices with a display buffer (m2h ```UseLCD:1``` and ```Lcd_DoubleBuffer:1```, all current devices with RCP); otherwise no answer (unknown command)
- a request with more than 2 bytes payload is not answered
- whole buffer ```[FF]``` (protocol 1.4): one IND with the info block and all pages, page after page (data byte ```page * width + x```). Payload = 6 + pages * width: 1606 bytes (Bocen 160 x 80), 1030 bytes (128 x 64), i.e. **longer than 251 bytes**. The device sends it directly from the display buffer (not through its 256-byte TX buffer, checksum calculated while sending), in one go between two drawing steps: the picture is consistent without the snapshot flag. Not on BLE (the frame does not fit the BLE buffer): there the answer is ERR ```[FF]```, as on firmware < 1.4 → fall back to the page readout. ```[FF, flags]``` is the same (flags ignored). Time: USB a few ms, UART 115200 baud ≈ 140 ms (Bocen)
- reference decoder / screenshot tool (ASCII + PNG): ```claude/25/rcplcd.py``` in the firmware repo (```full```, ```speed```)

### 2.26.1 example info @ SG2 (Bocen 160 x 80)
```
xx:xx:xx.xxx -> 01 12 00 00 13
                [RCP_START + GET_LCDBUFFER_REQ + payloadsize + CS]

xx:xx:xx.xxx <- 01 52 00 00 53
                [RCP_START + GET_LCDBUFFER_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 92 05 00 A0 50 0A 02 02 6C
                [RCP_START + GET_LCDBUFFER_IND + payloadsize + width + height + pages + LCDType + flags + CS]
```

| bytes (hex)  | content   | value                        |
|--------------|-----------|------------------------------|
| ```A0```     | width     | = 160                        |
| ```50```     | height    | = 80                         |
| ```0A```     | pages     | = 10                         |
| ```02```     | LCDType   | = 2 : Bocen BG16080          |
| ```02```     | flags     | = snapshot supported (1.1), not rotated |

Xiamen 128 x 64: ```01 92 05 00 80 40 08 00 02 5C``` (protocol 1.0: flags ```00```)

### 2.26.2 example page 0 @ SG2 (empty page)
```
xx:xx:xx.xxx -> 01 12 01 00 00 12
                [RCP_START + GET_LCDBUFFER_REQ + payloadsize + page (0) + CS]

xx:xx:xx.xxx <- 01 52 00 00 53
                [RCP_START + GET_LCDBUFFER_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 92 A1 00 00 00 00 ... 00 32
                [RCP_START + GET_LCDBUFFER_IND + payloadsize (161) + page (0) + 160 data bytes + CS]
```

### 2.26.3 example page out of range
```
xx:xx:xx.xxx -> 01 12 01 00 0A 18
                [RCP_START + GET_LCDBUFFER_REQ + payloadsize + page (10) + CS]

xx:xx:xx.xxx <- 01 52 00 00 53
                [RCP_START + GET_LCDBUFFER_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 D2 01 00 0A D8
                [RCP_START + GET_LCDBUFFER_ERR + payloadsize + page + CS]
```

### 2.26.4 example snapshot readout @ SG2 (protocol 1.1)
```
xx:xx:xx.xxx -> 01 12 02 00 00 01 10
                [RCP_START + GET_LCDBUFFER_REQ + payloadsize + page (0) + flags (01 = snapshot) + CS]
                -> takes the snapshot

xx:xx:xx.xxx <- 01 52 00 00 53
                [RCP_START + GET_LCDBUFFER_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 92 A1 00 00 ... CS
                [RCP_START + GET_LCDBUFFER_IND + payloadsize (161) + page (0) + 160 data bytes + CS]

xx:xx:xx.xxx -> 01 12 02 00 01 01 11
                [RCP_START + GET_LCDBUFFER_REQ + payloadsize + page (1) + flags (01 = snapshot) + CS]
                -> from the snapshot of page 0
...
xx:xx:xx.xxx -> 01 12 02 00 09 01 19
                [RCP_START + GET_LCDBUFFER_REQ + payloadsize + page (9) + flags (01 = snapshot) + CS]
```

### 2.26.5 example whole buffer in one frame @ SG2 (protocol 1.4)
⚠️ computed example (not captured yet), empty screen
```
xx:xx:xx.xxx -> 01 12 01 00 FF ED
                [RCP_START + GET_LCDBUFFER_REQ + payloadsize + FF (whole buffer) + CS]

xx:xx:xx.xxx <- 01 52 00 00 53
                [RCP_START + GET_LCDBUFFER_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 92 46 06 FF A0 50 0A 02 06 00 00 ... 00 D2
                [RCP_START + GET_LCDBUFFER_IND + payloadsize (0x0646 = 1606) + FF + width + height + pages + LCDType
                 + flags + 1600 data bytes (page 0 .. 9, 160 bytes each) + CS]
```

| bytes (hex)  | content   | value                                            |
|--------------|-----------|--------------------------------------------------|
| ```46 06```  | length    | = 1606 = 6 + 10 * 160                            |
| ```06```     | flags     | = snapshot supported + whole buffer (USB/UART)   |

### 2.26.6 example whole buffer over BLE (not available)
```
xx:xx:xx.xxx -> 01 12 01 00 FF ED
xx:xx:xx.xxx <- 01 52 00 00 53
xx:xx:xx.xxx <- 01 D2 01 00 FF 2D
                [RCP_START + GET_LCDBUFFER_ERR + payloadsize + FF + CS]  -> read page by page
```

## 2.27 GET_KEYS ```13``` (hex) : get the keys, their roles and state

Protocol 1.1. Describes the keys of the device for [SET_KEYS](#228-set_keys-33-hex--press-hold-or-release-keys-remotely). All devices have at least 4 keys, the BMA has 8.

**request** : no payload  
**IND** : ```[NrOfKeys, tick, longticks, repeatticks, pressed, remote, role[NrOfKeys]]```

| field       | description                                                                                   |
|-------------|-----------------------------------------------------------------------------------------------|
| NrOfKeys    | number of keys (4 .. 8), key n = bit n of a key mask                                          |
| tick        | key scan period in ms (50)                                                                    |
| longticks   | a key held this many ticks is a long press, then key repeat starts (8 = 400 ms)               |
| repeatticks | key repeat period in ticks (4 = 200 ms)                                                       |
| pressed     | key mask: keys pressed now (debounced, real or remote)                                        |
| remote      | key mask: keys pressed by SET_KEYS now (0 = remote press finished)                            |
| role[n]     | role bits of key n (one key can have several roles)                                           |

| role bit | key                              |
|----------|----------------------------------|
| ```01``` | Esc                              |
| ```02``` | Up                               |
| ```04``` | Enter                            |
| ```08``` | Down                             |
| ```10``` | On/Off                           |
| ```20``` | Start (BMA)                      |
| ```40``` | Print (BMA)                      |
| ```80``` | Save (BMA)                       |

- not admin-only; only on devices with keys (all current devices with RCP); otherwise no answer (unknown command)
- a request with payload is not answered

### 2.27.1 example @ SG2 (4 keys, Enter is also On/Off)
```
xx:xx:xx.xxx -> 01 13 00 00 12
                [RCP_START + GET_KEYS_REQ + payloadsize + CS]

xx:xx:xx.xxx <- 01 53 00 00 52
                [RCP_START + GET_KEYS_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 93 0A 00 04 32 08 04 00 00 01 02 14 08 BD
                [RCP_START + GET_KEYS_IND + payloadsize + NrOfKeys + tick + longticks + repeatticks + pressed + remote + 4 roles + CS]
```

| bytes (hex)        | content     | value                                  |
|--------------------|-------------|----------------------------------------|
| ```04```           | NrOfKeys    | = 4                                    |
| ```32```           | tick        | = 50 ms                                |
| ```08```           | longticks   | = 8 -> long press after 400 ms         |
| ```04```           | repeatticks | = 4 -> repeat every 200 ms             |
| ```00```           | pressed     | = no key pressed                       |
| ```00```           | remote      | = no remote key                        |
| ```01 02 14 08```  | roles       | key 0 Esc, key 1 Up, key 2 Enter + On/Off, key 3 Down |

BMA (8 keys): ```01 93 0E 00 08 32 08 04 00 00 01 02 04 08 10 20 40 80 55```

## 2.28 SET_KEYS ```33``` (hex) : press, hold or release keys remotely

Protocol 1.1. The device presses the keys itself for the given time, so the transfer time (USB, Bluetooth) does not change the length of the press. The keys go through the same debouncing as real keys: short press, long press, key repeat and key combinations work like on the device.

**request** : ```[mask]``` -> short press (100 ms)  
**request** : ```[mask, time LSB, time MSB]``` -> press for time ms  
**IND** : ```[mask, time LSB, time MSB]```  
**ERR** : ```[reason, valid mask]```

| field | description                                                                                                   |
|-------|---------------------------------------------------------------------------------------------------------------|
| mask  | keys to press, bit n = key n (see [GET_KEYS](#227-get_keys-13-hex--get-the-keys-their-roles-and-state)); several bits = key combination; ```00``` = release all remote keys |
| time  | unsigned 16 bit LE, ms; rounded up to 50 ms, at least 100 ms; ≥ 400 ms = long press + key repeat; ```FFFF``` = hold until the next SET_KEYS |

| ERR reason | description                                                            |
|------------|------------------------------------------------------------------------|
| ```01```   | mask has a bit ≥ NrOfKeys (valid mask = ```(1 << NrOfKeys) - 1```)     |
| ```02```   | keyboard not ready (device in power down)                              |

- a new SET_KEYS replaces the running one (mask and time)
- not admin-only; restarts the power-off timer
- the press ends after time; to wait for the end, read ```remote``` with GET_KEYS (```00``` = finished)
- power down and wake up release the remote keys
- other payload sizes are not answered

### 2.28.1 example short press Down @ SG2
```
xx:xx:xx.xxx -> 01 33 01 00 08 3B
                [RCP_START + SET_KEYS_REQ + payloadsize + mask (key 3) + CS]

xx:xx:xx.xxx <- 01 73 00 00 72
                [RCP_START + SET_KEYS_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 B3 03 00 08 64 00 DD
                [RCP_START + SET_KEYS_IND + payloadsize + mask + time (100 ms) + CS]
```

### 2.28.2 example long press Enter @ SG2 (1 s)
```
xx:xx:xx.xxx -> 01 33 03 00 04 E8 03 DE
                [RCP_START + SET_KEYS_REQ + payloadsize + mask (key 2) + time (1000 ms) + CS]

xx:xx:xx.xxx <- 01 73 00 00 72
                [RCP_START + SET_KEYS_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 B3 03 00 04 E8 03 5E
                [RCP_START + SET_KEYS_IND + payloadsize + mask + time + CS]
```

### 2.28.3 example hold Up, then release @ SG2
```
xx:xx:xx.xxx -> 01 33 03 00 02 FF FF 33
                [RCP_START + SET_KEYS_REQ + payloadsize + mask (key 1) + time (FFFF = hold) + CS]

xx:xx:xx.xxx <- 01 73 00 00 72
xx:xx:xx.xxx <- 01 B3 03 00 02 FF FF B3
                [CNF, IND]
                ... Up repeats every 200 ms ...

xx:xx:xx.xxx -> 01 33 01 00 00 33
                [RCP_START + SET_KEYS_REQ + payloadsize + mask (00 = release) + CS]

xx:xx:xx.xxx <- 01 73 00 00 72
xx:xx:xx.xxx <- 01 B3 03 00 00 64 00 D5
                [CNF, IND]
```

### 2.28.4 example key out of range @ SG2
```
xx:xx:xx.xxx -> 01 33 01 00 10 23
                [RCP_START + SET_KEYS_REQ + payloadsize + mask (key 4) + CS]

xx:xx:xx.xxx <- 01 73 00 00 72
                [RCP_START + SET_KEYS_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 F3 02 00 01 0F FE
                [RCP_START + SET_KEYS_ERR + payloadsize + reason (1) + valid mask (0F) + CS]
```

## 2.29 GET_LOGINFO ```14``` (hex) : get the state of the logs

Protocol 1.3, all user levels. The device has two logs in the external EEPROM: the **manual log** (log 0, stored with the Save key) and the **auto log** (log 1, stored by the timer while the auto log is on). A log holds series: a header (name, batch, user, calibration curve, sensor, start, end, averages) followed by its samples.

**request** : no payload  
**IND** : ```[format, flags, start u32, end u32, free u32, used man u32, used auto u32, samples man u16, samples auto u16, erase left u32]``` (all LE; 26 bytes up to protocol 1.3, 30 bytes since 1.4)

| field        | description                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------|
| format       | ```01``` = text format of [GET_LOGREC](#230-get_logrec-15-hex--read-the-log-records) (tags below) |
| flags        | bit 0: external EEPROM usable (logging possible); bit 1: auto log running; bit 2: busy (log view / edit / output open on the device: [SET_LOGDEL](#231-set_logdel-34-hex--delete-a-series-or-a-record) and [SET_LOGCLEAR](#232-set_logclear-35-hex--clear-a-log) are refused); bit 3 (1.4): [SET_LOGERASE](#233-set_logerase-36-hex--erase-the-log-area-fill-with-ff) running |
| start, end   | address range of the log area in the external EEPROM                                              |
| free         | free bytes between the two logs                                                                   |
| used         | bytes used by the log, deleted records included                                                   |
| samples      | number of samples of the running series (```0``` = no series running)                             |
| erase left   | protocol 1.4: bytes [SET_LOGERASE](#233-set_logerase-36-hex--erase-the-log-area-fill-with-ff) still has to erase (```0``` = no erase running); progress = 1 - left / left at the first poll |

### 2.29.1 example @ SG2 (manual log: 1 series with 2 samples, auto log: 1 series with 3 samples)
⚠️ computed example (not captured yet)
```
xx:xx:xx.xxx -> 01 14 00 00 15
                [RCP_START + GET_LOGINFO_REQ + payloadsize + CS]

xx:xx:xx.xxx <- 01 54 00 00 55
                [RCP_START + GET_LOGINFO_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 94 1A 00 01 01 60 B5 08 00 00 F8 0B 00 D6 41 03 00 66 00 00 00 64 00
                00 00 02 00 03 00 36
                [RCP_START + GET_LOGINFO_IND + payloadsize + format + flags + start + end + free + used man + used auto + samples man + samples auto + CS]
```

<br>

## 2.30 GET_LOGREC ```15``` (hex) : read the log records

Protocol 1.3, all user levels. Reads the records of one log, oldest first, in as many requests as needed. Every record comes as a text with tags, values formatted like on the display and in the log output of the device (decimals and unit from the device configuration): the host needs neither the record layout in the memory nor the device configuration.

**request** : ```[log, maxlen]``` -> start with the oldest record  
**request** : ```[log, maxlen, cursor (15 bytes)]``` -> continue  
**IND** : ```[log, cursor (15 bytes), n, n x [kind, addr u32, len, text]]```  
**ERR** : ```[log, code]```

| field   | description                                                                                                       |
|---------|-------------------------------------------------------------------------------------------------------------------|
| log     | ```00``` manual log, ```01``` auto log                                                                            |
| maxlen  | max. IND payload size; ```00``` = 251 (maximum); Bluetooth: 243 or less; values below 39 are raised to 39          |
| cursor  | where to continue: send it back **unchanged** with the next request (the content is internal to the device). Its first 4 bytes (LE) are ```FFFFFFFF``` at the end of the log |
| n       | number of records in this answer; ```00``` is possible (end of the log, or only deleted records read: max. 64 records are read per request) |
| kind    | ```48``` 'H' series header, ```4C``` 'L' manual sample, ```53``` 'S' auto sample                                 |
| addr    | address of the record (u32 LE): for [SET_LOGDEL](#231-set_logdel-34-hex--delete-a-series-or-a-record)          |
| len     | text length (no terminator)                                                                                       |
| text    | ```&``` + tag + value, see the table below (ISO-8859-1)                                                          |

- the device puts as many records into one answer as fit into maxlen; a single record longer than maxlen is cut
- deleted records are left out; fields hidden in the device configuration are left out (the tags are optional)
- the logs may grow between two requests: new records are read with the next request
- ```&``` in a text (name, batch, user) is sent as ```+```; trailing blanks are removed

| tag  | header 'H'                                                                       | sample 'L' / 'S'                                              |
|------|----------------------------------------------------------------------------------|---------------------------------------------------------------|
| &L   | name (supplier / wood)                                                           | –                                                             |
| &C   | batch number                                                                     | –                                                             |
| &U   | user                                                                             | –                                                             |
| &n   | calibration curve index in hex (name: [GET_FNNAME](#210-rcp-get_fnname-08-hex--get-device-calibration-curve-nroffnfncidx-and-string)) | – |
| &x   | sensor index 0..NrOfSens-1 in hex (name: [GET_SNNAME](#212-rcp-get_snname-09-hex--get-device-sensor-name-string--nrofsensfncidx-and-string)) | – |
| &D   | start, ```yy.mm.dd HH:MM:SS``` ([1.7.2](#172-short-timestamp-string))           | 'L': time stored with the sample; 'S': start + (number − 1) × interval |
| &E   | end, ```yy.mm.dd HH:MM:SS```                                                     | –                                                             |
| &P   | interval in seconds (auto log only)                                              | –                                                             |
| &Z   | number of samples                                                                | sample number 1, 2, …                                         |
| &F   | average moisture (```&H``` on devices showing the moisture in mH)                | moisture (```&H```)                                           |
| &T   | average temperature                                                              | temperature                                                   |
| &W &G &B &A | weight devices only: weight, moisture content, bulk weight, atro weight    | same                                                          |

| ERR code | description                                                                                   |
|----------|-----------------------------------------------------------------------------------------------|
| ```01``` | log not 0 or 1                                                                                |
| ```02``` | the cursor does not point to a record (log cleared in the meantime): start again without cursor |
| ```03``` | no external EEPROM (device runs without logs)                                                 |

- other payload sizes are not answered
- the text format is not the same as the CLI log output (```&s```, ```&S```: columns with tabulators, names instead of indices, checksum handshake per record)

### 2.30.1 example read the manual log with maxlen 120 @ SG2 (1 series, 2 samples)
⚠️ computed example (not captured yet). The 1st answer has only the header (105 bytes), the next record would not fit into 120 bytes; the 2nd answer has both samples (103 bytes) and the end cursor.
```
xx:xx:xx.xxx -> 01 15 02 00 00 78 6E
                [RCP_START + GET_LOGREC_REQ + payloadsize + log (0 = manual) + maxlen (120) + CS]

xx:xx:xx.xxx <- 01 55 00 00 54
                [RCP_START + GET_LOGREC_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 95 69 00 00 B2 B5 08 00 00 00 03 24 41 11 6B 00 00 00 00 01 48 60 B5
                08 00 52 26 4C 46 69 63 68 74 65 26 43 34 37 31 31 26 55 41 57 26 6E 30
                33 26 78 30 30 26 44 32 36 2E 31 32 2E 30 33 20 31 30 3A 31 35 3A 30 30
                26 45 32 36 2E 31 32 2E 30 33 20 31 30 3A 31 38 3A 33 30 26 5A 32 26 46
                31 34 2E 32 25 26 54 32 31 2E 35 B0 43 E5
                [RCP_START + GET_LOGREC_IND + payloadsize + log + cursor (15) + n (1) + kind 'H' + addr + len + text + CS]

xx:xx:xx.xxx -> 01 15 11 00 00 78 B2 B5 08 00 00 00 03 24 41 11 6B 00 00 00 00 6E
                [RCP_START + GET_LOGREC_REQ + payloadsize + log + maxlen + cursor (as received) + CS]

xx:xx:xx.xxx <- 01 55 00 00 54
                [CNF]

xx:xx:xx.xxx <- 01 95 67 00 00 FF FF FF FF 02 00 03 24 41 11 6B 00 00 00 00 02 4C B2 B5
                08 00 25 26 5A 31 26 44 32 36 2E 31 32 2E 30 33 20 31 30 3A 31 35 3A 30
                30 26 46 31 34 2E 30 25 26 54 32 31 2E 34 B0 43 4C BC B5 08 00 25 26 5A
                32 26 44 32 36 2E 31 32 2E 30 33 20 31 30 3A 31 38 3A 33 30 26 46 31 34
                2E 34 25 26 54 32 31 2E 36 B0 43 EA
                [RCP_START + GET_LOGREC_IND + payloadsize + log + cursor (addr FFFFFFFF = end) + n (2) + 2 x (kind 'L' + addr + len + text) + CS]
```

texts of the 3 records:
```
H 0008B560 "&LFichte&C4711&UAW&n03&x00&D26.12.03 10:15:00&E26.12.03 10:18:30&Z2&F14.2%&T21.5°C"
L 0008B5B2 "&Z1&D26.12.03 10:15:00&F14.0%&T21.4°C"
L 0008B5BC "&Z2&D26.12.03 10:18:30&F14.4%&T21.6°C"
```

### 2.30.2 example old cursor after the log was cleared
⚠️ computed example (not captured yet)
```
xx:xx:xx.xxx -> 01 15 11 00 00 00 B2 B5 08 00 00 00 03 24 41 11 6B 00 00 00 00 16
                [RCP_START + GET_LOGREC_REQ + payloadsize + log + maxlen (0 = 251) + old cursor + CS]

xx:xx:xx.xxx <- 01 55 00 00 54
                [CNF]

xx:xx:xx.xxx <- 01 D5 02 00 00 02 D4
                [RCP_START + GET_LOGREC_ERR + payloadsize + log + code (2 = no valid record: start again) + CS]
```

<br>

## 2.31 SET_LOGDEL ```34``` (hex) : delete a series or a record

Protocol 1.3, all user levels. Marks a record as deleted, like the edit log menu of the device. A header deletes the whole series (header and samples). The memory is not freed (only [SET_LOGCLEAR](#232-set_logclear-35-hex--clear-a-log) does that). Deleting the running series ends it: the next sample starts a new series.

**request** : ```[log, addr u32]``` (addr from [GET_LOGREC](#230-get_logrec-15-hex--read-the-log-records))  
**IND** : ```[log, addr u32, count u16]``` (count = records marked)  
**ERR** : ```[log, code]```

| ERR code | description                                                                 |
|----------|-----------------------------------------------------------------------------|
| ```01``` | log not 0 or 1                                                              |
| ```02``` | no valid record at addr                                                     |
| ```03``` | no external EEPROM                                                          |
| ```04``` | busy: log view / edit / output open on the device, try again later          |

### 2.31.1 example delete the series of 2.30.1
⚠️ computed example (not captured yet)
```
xx:xx:xx.xxx -> 01 34 05 00 00 60 B5 08 00 ED
                [RCP_START + SET_LOGDEL_REQ + payloadsize + log (0) + addr (0008B560 = header) + CS]

xx:xx:xx.xxx <- 01 74 00 00 75
                [RCP_START + SET_LOGDEL_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 B4 07 00 00 60 B5 08 00 03 00 6C
                [RCP_START + SET_LOGDEL_IND + payloadsize + log + addr + count (3 = header + 2 samples) + CS]
```

### 2.31.2 example log view open on the device
⚠️ computed example (not captured yet)
```
xx:xx:xx.xxx -> 01 34 05 00 00 60 B5 08 00 ED
                [RCP_START + SET_LOGDEL_REQ + payloadsize + log + addr + CS]

xx:xx:xx.xxx <- 01 74 00 00 75
                [CNF]

xx:xx:xx.xxx <- 01 F4 02 00 00 04 F3
                [RCP_START + SET_LOGDEL_ERR + payloadsize + log + code (4 = busy) + CS]
```

<br>

## 2.32 SET_LOGCLEAR ```35``` (hex) : clear a log

Protocol 1.3, all user levels. Clears the manual and/or the auto log, like the clear menu of the device (CLI: ```&c```, ```&C```).

**request** : ```[mask]``` bit 0 = manual log, bit 1 = auto log  
**IND** : ```[mask]```  
**ERR** : ```[mask, code]``` (codes as [SET_LOGDEL](#231-set_logdel-34-hex--delete-a-series-or-a-record); ```01``` = mask 0 or > 3)

### 2.32.1 example clear both logs
⚠️ computed example (not captured yet)
```
xx:xx:xx.xxx -> 01 35 01 00 03 36
                [RCP_START + SET_LOGCLEAR_REQ + payloadsize + mask (3 = manual + auto) + CS]

xx:xx:xx.xxx <- 01 75 00 00 74
                [RCP_START + SET_LOGCLEAR_CNF + payloadsize + CS]

xx:xx:xx.xxx <- 01 B5 01 00 03 B6
                [RCP_START + SET_LOGCLEAR_IND + payloadsize + mask + CS]
```

- the old records stay in the EEPROM (only the log pointers are reset); to remove them use [SET_LOGERASE](#233-set_logerase-36-hex--erase-the-log-area-fill-with-ff)
- protocol 1.4: ERR ```[mask, 04]``` while an erase is running

<br>

## 2.33 SET_LOGERASE ```36``` (hex) : erase the log area (fill with FF)

Protocol 1.4, all user levels. Clears the selected logs like [SET_LOGCLEAR](#232-set_logclear-35-hex--clear-a-log) and then overwrites the free log area with ```FF```, so no old record is left in the external EEPROM.

**request** : ```[mask]``` bit 0 = manual log, bit 1 = auto log (```03``` = both)  
**CNF** : at once, the erase runs in the background  
**IND** : ```[mask, pages u16]``` when the erase has finished (pages = EEPROM pages of 256 bytes written)  
**ERR** : ```[mask, code]```: at once ```01``` mask 0 or > 3, ```03``` external EEPROM not usable, ```04``` busy (log view open on the device or an erase already running); at the end ```05``` a page write failed (erase stopped)

| mask | erased area                                                                 |
|------|-----------------------------------------------------------------------------|
| 01   | start of the log area up to the auto log (manual log + free space)          |
| 02   | end of the manual log up to the end of the log area (free space + auto log) |
| 03   | the whole log area                                                          |

- the device keeps working while erasing (one EEPROM page per main loop, ≈ 29 ms); a measurement stored meanwhile is kept
- duration: whole area of the SG2 (≈ 973 pages) ≈ 30 s (estimate) - wait for the IND with a timeout ≥ 60 s
- progress: poll [GET_LOGINFO](#229-get_loginfo-14-hex--get-the-state-of-the-logs) (flags bit 3, erase left); its CNF/IND can come before the IND of the erase - tell the frames apart by the command byte
- the IND goes to the interface that sent the request; the device does not power down while erasing

### 2.33.1 example erase both logs @ SG2
⚠️ computed example (not captured yet)
```
xx:xx:xx.xxx -> 01 36 01 00 03 35
                [RCP_START + SET_LOGERASE_REQ + payloadsize + mask (3 = manual + auto) + CS]

xx:xx:xx.xxx <- 01 76 00 00 77
                [RCP_START + SET_LOGERASE_CNF + payloadsize + CS]

                ... about 30 s (GET_LOGINFO meanwhile: flags bit 3 set, erase left counts down) ...

xx:xx:xx.xxx <- 01 B6 03 00 03 CD 03 79
                [RCP_START + SET_LOGERASE_IND + payloadsize + mask + pages (0x03CD = 973) + CS]
```

### 2.33.2 example erase already running
```
xx:xx:xx.xxx -> 01 36 01 00 03 35
xx:xx:xx.xxx <- 01 76 00 00 77
xx:xx:xx.xxx <- 01 F6 02 00 03 04 F2
                [RCP_START + SET_LOGERASE_ERR + payloadsize + mask + code (04 = busy) + CS]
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
            - [1.2.1 Frame rules](#121-frame-rules)
        - [1.3 RCP Checksum](#13-rcp-checksum)
        - [1.4 one byte MCU signature](#14-one-byte-mcu-signature)
        - [1.5 BTStatus](#15-btstatus)
        - [1.6 Language codes](#16-language-codes)
            - [1.6.1 Language code Array](#161-language-code-array)
        - [1.7 Time/Date formats in protocols](#17-timedate-formats-in-protocols-)
        - [1.7.1 Unix Timestamp unsigned 32 bit LE](#171-unix-timestamp-unsigned-32-bit-le)
        - [1.7.2 short Timestamp string](#172-short-timestamp-string)
        - [1.8 RCP protocol version](#18-rcp-protocol-version)
    - [2. RCP Commands >_](#2-rcp-commands-_)
        - [2.1 RCP PING_REQ 00 hex : fast connection test or protocol detection](#21-rcp-ping_req-00-hex--fast-connection-test-or-protocol-detection)
            - [2.1.1 RCP Protocol ping short - fast connection test without serial number](#211-rcp-ping-short---fast-connection-test-without-serial-number)
            - [2.1.2 RCP Protocol ping long - detection with serial number Ping + '%' / Ping + '&&%'](#212-rcp-ping-long---detection-with-serial-number-ping----ping--)
        - [2.2 RCP GET_STATUS_REQ 01 hex : only responses - no function implemented yet](#22-rcp-get_status_req-01-hex--only-responses---no-function-implemented-yet)
            - [2.2.1 example get different sensor in given language](#221-example-with-payloadsize0)
        - [2.3 RCP SYSCMD_REQ 20 hex : System command with sub-commands](#23-rcp-syscmd_req-20-hex--system-command-with-sub-commands)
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
        - [2.9 RCP SET_DATETIME 26 hex : Set date + time via unix-timestamp or string](#29-rcp-set_datetime-26-hex--set-date--time-via-unix-timestamp-or-string)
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
            - [2.14.1 example @ SG2 4 sensors, sensor 2 active](#2141-example--sg2-4-sensors-sensor-2-active)
        - [2.15 RCP GET_DEVICEINFO 0C hex : Get device info structure](#215-rcp-get_deviceinfo-0c-hex--get-device-info-structure)
            - [2.15.1 example - older firmware](#2151-example----older-firmware-062026-96-bytes-the-table-below-differs-from-the-current-structure-above)
            - [2.15.2 sub-commands](#2152-sub-commands)
        - [2.16 GET_LSTIDX 0D hex : Get LstIdx/LstIdxArr m2h-parameters/settings sorted in pLstIdx](#216-get_lstidx-0d-hex--get-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
            - [2.16.1 example](#2161-example)
        - [2.17 SET_LSTIDX 2D hex : set LstIdx/LstIdxArr m2h-parameters/settings sorted in pLstIdx](#217-set_lstidx-2d-hex--set-lstidxlstidxarr-m2h-parameterssettings-sorted-in-plstidx)
            - [2.17.1 example](#2171-example)
        - [2.18 GET_VARS 0E hex : Get m2h-variable Var or the whole Var-Array via sorted pVars](#218-get_vars-0e-hex--get-m2h-variable-var-or-the-whole-var-array-via-sorted-pvars)
            - [2.18.1 example](#2181-example)
        - [2.19 GET_FNDESC 0F hex : describe a calibration curve or sensor admin](#219-get_fndesc-0f-hex--describe-a-calibration-curve-or-sensor-admin)
            - [2.19.1 example @ SG2 calibration curve 0](#2191-example--sg2-calibration-curve-0)
            - [2.19.2 example not in admin mode](#2192-example-not-in-admin-mode)
        - [2.20 GET_FNCURVE 10 hex : get the points of a sub-curve admin](#220-get_fncurve-10-hex--get-the-points-of-a-sub-curve-admin)
            - [2.20.1 example @ SG2 calibration curve 0, sub-curve 1 Tcorrection](#2201-example--sg2-calibration-curve-0-sub-curve-1-tcorrection)
        - [2.21 SET_FNCURVE 30 hex : set the points of a sub-curve admin](#221-set_fncurve-30-hex--set-the-points-of-a-sub-curve-admin)
            - [2.21.1 example @ SG2 calibration curve 0, sub-curve 1](#2211-example--sg2-calibration-curve-0-sub-curve-1-same-points-other-order)
            - [2.21.2 example two points with the same x](#2212-example-two-points-with-the-same-x)
        - [2.22 GET_FNTEXT 11 hex : get the name of a calibration curve or sensor admin](#222-get_fntext-11-hex--get-the-name-of-a-calibration-curve-or-sensor-admin)
            - [2.22.1 example @ SG2 calibration curve 0 in english](#2221-example--sg2-calibration-curve-0-in-english)
        - [2.23 SET_FNTEXT 31 hex : set the name of a calibration curve or sensor admin](#223-set_fntext-31-hex--set-the-name-of-a-calibration-curve-or-sensor-admin)
            - [2.23.1 example @ SG2 calibration curve 0 in english](#2231-example--sg2-calibration-curve-0-in-english)
        - [2.24 SET_FNDEFAULT 32 hex : restore the factory curves admin](#224-set_fndefault-32-hex--restore-the-factory-curves-admin)
            - [2.24.1 example calibration curve 8](#2241-example-calibration-curve-8)
            - [2.24.2 example external sensor](#2242-example-external-sensor)
        - [2.25 GET_RCPVERSION 07 hex : get the RCP protocol version](#225-get_rcpversion-07-hex--get-the-rcp-protocol-version)
            - [2.25.1 example](#2251-example)
        - [2.26 GET_LCDBUFFER 12 hex : read the display content LCD buffer](#226-get_lcdbuffer-12-hex--read-the-display-content-lcd-buffer)
            - [2.26.1 example info @ SG2 Bocen 160 x 80](#2261-example-info--sg2-bocen-160-x-80)
            - [2.26.2 example page 0 @ SG2 empty page](#2262-example-page-0--sg2-empty-page)
            - [2.26.3 example page out of range](#2263-example-page-out-of-range)
            - [2.26.4 example snapshot readout @ SG2 protocol 1.1](#2264-example-snapshot-readout--sg2-protocol-11)
            - [2.26.5 example whole buffer in one frame @ SG2 protocol 1.4](#2265-example-whole-buffer-in-one-frame--sg2-protocol-14)
            - [2.26.6 example whole buffer over BLE not available](#2266-example-whole-buffer-over-ble-not-available)
        - [2.27 GET_KEYS 13 hex : get the keys, their roles and state](#227-get_keys-13-hex--get-the-keys-their-roles-and-state)
            - [2.27.1 example @ SG2 4 keys, Enter is also On/Off](#2271-example--sg2-4-keys-enter-is-also-onoff)
        - [2.28 SET_KEYS 33 hex : press, hold or release keys remotely](#228-set_keys-33-hex--press-hold-or-release-keys-remotely)
            - [2.28.1 example short press Down @ SG2](#2281-example-short-press-down--sg2)
            - [2.28.2 example long press Enter @ SG2 1 s](#2282-example-long-press-enter--sg2-1-s)
            - [2.28.3 example hold Up, then release @ SG2](#2283-example-hold-up-then-release--sg2)
            - [2.28.4 example key out of range @ SG2](#2284-example-key-out-of-range--sg2)
        - [2.29 GET_LOGINFO 14 hex : get the state of the logs](#229-get_loginfo-14-hex--get-the-state-of-the-logs)
            - [2.29.1 example @ SG2](#2291-example--sg2-manual-log-1-series-with-2-samples-auto-log-1-series-with-3-samples)
        - [2.30 GET_LOGREC 15 hex : read the log records](#230-get_logrec-15-hex--read-the-log-records)
            - [2.30.1 example read the manual log with maxlen 120 @ SG2](#2301-example-read-the-manual-log-with-maxlen-120--sg2-1-series-2-samples)
            - [2.30.2 example old cursor after the log was cleared](#2302-example-old-cursor-after-the-log-was-cleared)
        - [2.31 SET_LOGDEL 34 hex : delete a series or a record](#231-set_logdel-34-hex--delete-a-series-or-a-record)
            - [2.31.1 example delete the series of 2.30.1](#2311-example-delete-the-series-of-2301)
            - [2.31.2 example log view open on the device](#2312-example-log-view-open-on-the-device)
        - [2.32 SET_LOGCLEAR 35 hex : clear a log](#232-set_logclear-35-hex--clear-a-log)
            - [2.32.1 example clear both logs](#2321-example-clear-both-logs)
        - [2.33 SET_LOGERASE 36 hex : erase the log area fill with FF](#233-set_logerase-36-hex--erase-the-log-area-fill-with-ff)
            - [2.33.1 example erase both logs @ SG2](#2331-example-erase-both-logs--sg2)
            - [2.33.2 example erase already running](#2332-example-erase-already-running)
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