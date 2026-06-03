# RCP Protocol (Command Interface) 

## Version 0.1 - !!! draft !!!

## Date 01.06.2026

## History

| Version | Notes                         | Date       |
|---------|-------------------------------|------------|
|  0.1    | first release - draft         | 01.06.2026 |

## Requirements
- fast + efficient
- checksum
- binary format
- supports bluetooth wuespp (Proteus III)

## Supported Commands
- ✅ get device information
- ✅ switch between old and new protocol
- ✅ get calibration curves
- ✅ selection of calibration curves
- ✅ execute adjust (offset ?)
- ✅ get actual measured values (display)
- ✅ send after action (auto-send / "Online Senden") - replacement for Log
- ✅ get and set date + time (seconds since 1970 : [unixtimestamp](https://www.unixtimestamp.com))
- ✅ get and set date + time by string (formating as with "&d" command "yy.mm.dd HH:MM:SS")
- ✅ get and set display menu language
- ✅ get battery / accumulator charge condition in 25% steps
- ✅ remote Power Up - works on Uart only
- ✅ remote Power Down - works on Uart only

## Future Commands
- ❌ starting of measurement (i.e. BMA)
- ❌ get last measured values - Logs
- ❌ clear last measured and stored values - Logs
- ❌ clear all measured and stored values - Logs
- ❌ lock / unklock keys for display menu
- ❌ enable / disable auto-send function 
- ❌ framecounter for bigger messages
  

## 1. General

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
|   _REQ   |    0x00     |  Request data  / trigger actions        |
|   _CNF   |    0x40     |  Conformation                           |
|   _IND   |    0x80     |  Indication / Response data             |
|   _CNF   |    0xC0     |  Error                                  |


## 1.1 Abbreviations

| Abbreviation   | Name                       |  Description                               |
|----------------|----------------------------|--------------------------------------------|
| CS             | checksum                   |                                            |
| LE             | little endian              |                                            |
| CLI            | command line interface     | classic hmc protocol                       |
| RCP            | remote control protocol    | new hmc protocol described in this docu    |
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

## 1.4 1 byte MCU signature

This byte represents the cpu derivat of a hmc device (hmc status-menue)

| char | Signature16 | MCU derivat  |
|-     |-            |-             |
|  'G' | 97 52       | ATxmega128C3 |
|  'H' | 97 48       | ATxmega128D3 |
|  'I' | 97 51       | ATxmega192C3 |
|  'J' | 97 49       | ATxmega192D3 |      
|  'K' | 98 46       | ATxmega256C3 |      
|  'L' | 98 44       | ATxmega256D3 |      
|  'M' | 98 45       | ATxmega384C3 |      
|  'N' | 98 47       | ATxmega384D3 |      
|  '1' | 95 02       | ATmega32     |      
|  '2' | 96 02       | ATmega64     |      
|  '9' | 96 09       | ATmega644    |      
|  'A' | 96 0a       | ATmega644P   |      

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

## 1.6 language codes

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

- example: the language code array for with 10 lanugages looks like this
    ```
    deenfritesptczpl??ru
    ```


## ohter notes 
A unix timestamp converter can be found on https://www.unixtimestamp.com/

<br><br>

# 2.RCP Commands

## 2.1 RCP PING_REQ [0x00] : fast connection test or protocol detection

### 2.2.1 RCP Protocol ping short - fast connection test without serial number 
- example plain (short) command
    ```
    14:45:12.242 -> 01 00 00 00 01  
                    [RCP_START+PING_REQ+payloadsize+CS]

    14:45:12.577 <- 01 40 00 00 41
                    [RCP_START+PING_CNF+payloadsize+CS]

    14:45:12.579 <- 01 80 00 00 81 
                    [RCP_START+PING_IND+payloadsize+CS]
    ```

 ### 2.2.2 RCP Protocol ping long - detection with serial number (Ping + '%' / Ping + '&&%')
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
    Example without detection:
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
                    01 00   = RCP_START+PING_REQ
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


## 2.2 RCP GET_STATUS_REQ [0x01] : only responses - no function implemted yet

### payloadsize=0:
-   example with payloadsize=0:
    ```
    16:56:09.973 -> 01 01 00 00 00
                    [RCP_START+GET_STATUS_REQ]

    16:56:10.152 -> 01 41 00 00 40
                    [RCP_START+GET_STATUS_CNF]

    16:56:10.154 -> 01 81 00 00 80
                    [RCP_START+GET_STATUS_IND]
    ```

## 2.3 RCP SYSCMD_REQ [0x20] : System command with sub-commands

### 2.3.1 RcpSubSysCmdReset [0x00] : Hard Reset of HMC via watchdog
-   example:
    ```
    15:46:55.687 -> 01 20 01 00 00 20
                    [SYSCMD_REQ + RcpSubSysCmdReset]

    15:46:56.003 <- 01 60 01 00 00 60
                    [SYSCMD_CNF + RcpSubSysCmdReset]

    15:46:56.010 <- 01 A0 01 00 00 A0
                    [SYSCMD_IND + RcpSubSysCmdReset]
    ```

### 2.3.2 RcpSubSysCmdPowerOff [0x01] : Power off HMC (same as pressing power-button)
!!! Note : only avaliable for devices with Sleepmode
-   working example - device with Sleepmode:
    ```
    15:53:29.270 -> 01 20 01 00 01 21
                    [SYSCMD_REQ + RcpSubSysCmdPowerOff]

    15:53:29.606 <- 01 60 01 00 01 61
                    [SYSCMD_CNF + RcpSubSysCmdPowerOff]

    15:53:29.609 <- 01 A0 01 00 01 A1
                    [SYSCMD_IND + RcpSubSysCmdPowerOff]                   
    ```
-   not working example - device without Sleepmode:
    ```
    15:53:29.270 -> 01 20 01 00 01 21
                    [SYSCMD_REQ + RcpSubSysCmdPowerOff]
                    
    15:53:29.606 <- 01 E0 01 00 01 E1
                    [SYSCMD_ERR + RcpSubSysCmdPowerOff]
    ```

### 2.3.3 RcpSubSysCmdContrast [0x02] : set display contrast of HMC
value range contrast is 0-30 (15=default)
-   example set contrast to 7:
    ```
    16:05:08.133 -> 01 20 02 00 02 07 26
                    [SYSCMD_REQ + RcpSubSysCmdContrast + Value=7]

    16:05:08.312 <- 01 60 01 00 02 62
                    [SYSCMD_CNF + RcpSubSysCmdContrast]

    16:05:08.314 <- 01 A0 01 00 02 A2
                    [SYSCMD_IND + RcpSubSysCmdContrast]

    ```
-   example set contrast to 15:
    ```
    16:05:08.133 -> 01 20 02 00 02 0F 2E
                    [SYSCMD_REQ + RcpSubSysCmdContrast + Value=15]

    16:05:08.312 <- 01 60 01 00 02 62
                    [SYSCMD_CNF + RcpSubSysCmdContrast]

    16:05:08.314 <- 01 A0 01 00 02 A2
                    [SYSCMD_IND + RcpSubSysCmdContrast]
    ```

### 2.3.4 RcpSubSysCmdAdjust [0x03] : run adjust on HMC
!!! Note : only avaliable on devices with adjust menu<br>
The timeout value varies on device but mostly it is 320 * 50 ms (~ 16 seconds)
-   example with timeout + error:
    ```
    16:13:17.674 -> 01 20 01 00 03 23
                    [SYSCMD_REQ + RcpSubSysCmdAdjust]

    16:13:17.978 <- 01 60 03 00 03 01 40 20
                    [SYSCMD_CNF + RcpSubSysCmdAdjust + Timeout]

    16:13:34.018 <- 01 E0 01 00 03 E3
                    [SYSCMD_ERR + RcpSubSysCmdAdjust]
    ```
-   example with no error:
    ```
    16:13:17.674 -> 01 20 01 00 03 23
                    [SYSCMD_REQ + RcpSubSysCmdAdjust]

    16:13:17.978 <- 01 60 03 00 03 01 40 20
                    [SYSCMD_CNF + RcpSubSysCmdAdjust + Timeout]

    16:13:19.034 <- 01 A0 01 00 03A3 
                    [SYSCMD_IND + RcpSubSysCmdAdjust]
    ```
### 2.3.5 RcpSubSysCmdExitList [0x04] : exit from lists or adjust menues
    ```
    16:25:53.033 -> 01 20 01 00 04 24
                    [SYSCMD_REQ + RcpSubSysCmdExitList]

    16:25:53.686 <- 01 60 01 00 04 64
                    [SYSCMD_CNF + RcpSubSysCmdExitList]

    16:25:53.688 <- 01 A0 01 00 04 A4
                    [SYSCMD_IND + RcpSubSysCmdExitList]
    ```

### 2.3.6 all other RcSubSys-commands [0x05-0xff] : no respond from HMC

## 2.4 RCP SET_CMDMODE [0x22] : Set device command-mode
-   example : set to CLI mode
    ```
    08:54:29.682 -> 01 22 01 00 00 22
                    [RCP_START+SET_CMDMODE_REQ]

    08:54:30.073 <- 01 62 00 00 63
                    [RCP_START+SET_CMDMODE_CNF]

    08:54:30.546 <- 01 A2 01 00 00 A2
                    [RCP_START+SET_CMDMODE_IND]
    ```
-   example : set to RCP mode - mostly you have to send the command two times<br>
    !!! Note that this command is only accepted / processed in main-menu like all other 'CLI'-commands
    ```
    08:59:26.973 -> 01 22 01 00 01 23
                    [RCP_START+SET_CMDMODE_REQ]

    08:59:27.190 <- 01 62 00 00 63
                    [RCP_START+SET_CMDMODE_CNF]

    08:59:27.670 <- 01 A2 01 00 01 A3
                    [RCP_START+SET_CMDMODE_IND]
    ```

## 2.5 RCP GET_MEASUREMENT [0x03] : Get device measurement extended string
same string as [CLI-command](#3-cli-protocol-means-command-line-interface) ['&M'](#33-cli-command-measure-long-m) witch is a extended version of the CLI-command ['&m'](#33-cli-command-measure-short-m) - [see also](#3-cli-protocol-means-command-line-interface)

-   example with payloadsize=0 @ AMP500_M6 ( = device with LOG_SERIENNR Startstring : "SN: " ) :
    ```
    12:37:41.580 -> 01 03 00 00 02
                    [RCP_START+GET_MEASUREMENT_REQ]

    12:37:41.876 <- 01 43 00 00 42
                    [RCP_START+GET_MEASUREMENT_CNF]

    12:37:41.879 <- 01 83 58 00 
                    26 53 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20
                    20 34 34 30 35 09 26 46 20 32 2E 34 26 54 20 33 34
                    2E 30 B0 26 44 32 36 2E 30 35 2E 32 36 20 31 36 3A
                    33 34 3A 35 33 26 58 41 50 35 30 30 2D 4D 36 26 6E
                    31 34 26 4E 52 65 66 65 72 65 6E 7A 26 54 45 44 31
                    42 0D 0A 6B
                   "&SSN: emco        4405<\t>&F 2.4&T 34.0°&D26.05.26"
                   "16:34:53&XAP500-M6&n14&NReferenz&TED1B<\r><\n>"
    ```
    ### detailed explanation of response :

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


-   example with payloadsize=0 @ FS3 Device :
    ```
    17:01:12.398 -> 01 03 00 00 02
                    [RCP_START+GET_MEASUREMENT_REQ]

    17:01:12.736 <- 01 43 00  00 42
                    [RCP_START+GET_MEASUREMENT_CNF]

    17:01:12.739 <- 01 83 4F 00 
                    26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31
                    39 34 09 26 46 37 39 2E 38 26 54 20 32 38 2E 30
                    B0 26 44 32 36 2E 30 35 2E 32 37 20 31 36 3A 32
                    39 3A 35 38 26 58 46 53 33 26 6E 31 41 26 4E 52
                    65 66 65 72 65 6E 7A 26 54 45 44 35 34 0D 0A 6F
                   "&Shumimeter   3194<\t>&F79.8&T 28.0°&D26.05.27 "
                   "16:29:58&XFS3&n1A&NReferenz&TED54<\r><\n>"
    ```
    ### detailed explanation of response :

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

## 2.6 RCP GET_LANGUAGE [0x04] : Get device language array + device language
-   example with payloadsize=0 on FS3 Device :
    ```
    17:18:24.195 -> 01 04 00 00 05
                    [RCP_START+GET_LANGUAGE_REQ]

    17:18:24.570 <- 01 44 00 00 45
                    [RCP_START+GET_LANGUAGE_CNF]

    17:18:24.571 <- 01 84 16 00 0A 00 64 65 65 6E 66 72 69 74 65 73 70 74 63 7A 70 6C 3F 3F 72 75 8A

    ```
    ### detailed explanation of response :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```84```                         | GET_LANGUAGE_IND               | indication of GET_LANGUAGE_REQ              |
    | ```16 00 ```                     | payloadsize (LSB first) = 22   | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```0A```                         | 1 byte number of languages     | = 10                                        |
    | ```00```                         | 1 byte active language index   | = 0 (in this case german)                   |
    | ```64 65 65 6E 66 72 69 74 65 73 70 74 63 7A 70 6C 3F 3F 72 75``` | (number of languages * 2) bytes   | = "deenfritesptczpl??ru" [see](#16-language-codes) |
    | **end  RCP payload part**        |
    | ```43```                         | RCP checksum                   | [see](#13-rcp-checksum)

## 2.7 RCP SET_LANGUAGE [0x24] : Set device device language
-   example
    ```
    17:32:05.769 -> 01 24 01 00 01 25
                    [RCP_START+SET_LANGUAGE_REQ+payloadsize+payload+CS]

    17:32:06.099 <- 01 64 00 00 65
                    [RCP_START+SET_LANGUAGE_CNF+payloadsize+CS]

    17:32:06.101 <- 01 A4 00 00 A5
                    [RCP_START+SET_LANGUAGE_IND+payloadsize+CS]
    ```
    ### detailed explanation of request SET_LANGUAGE_REQ :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```24```                         | SET_LANGUAGE_REQ               |                                             |
    | ```01 00```                      | payloadsize (LSB first) = 1    | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```01```                         | 1 byte languages index         | = 1 : in this case : english                |
    | **end  RCP payload part**        |
    | ```25```                         | RCP checksum                   | [see](#13-rcp-checksum)

## 2.8 RCP GET_DATETIME [0x06] : Get date+time as unix-timestamp and string
-   example
    ```
    09:05:44.438 -> 01 06 00 00 07
                    [RCP_START+GET_DATETIME_REQ+payloadsize+CS]

    09:05:44.773 <- 01 46 00 00 47
                    [RCP_START+GET_DATETIME_CNF+payloadsize+CS]

    09:05:44.774 <- 01 86 16 00 45 C2 1A 6A 32 36 2E 30 35 2E 33 30 20 31
                    30 3A 35 36 3A 30 35 00 43
    ```
    ### detailed explanation of response GET_DATETIME_IND :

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


## 2.9 RCP SET_DATETIME [0x26] : Set date+time via unix-timestamp or string
-   example by unix-timestamp
    ```
    09:20:07.995 -> 01 26 04 00 B0 18 AF 69 4D
                    [RCP_START+SET_DATETIME_REQ+payloadsize+payload+CS] 
 
    09:20:08.364 <- 01 66 00 00 67 
                    [RCP_START+SET_DATETIME_CNF+payloadsize+CS]

    09:20:08.367 <- 01 A6 00 00 A7 
                    [RCP_START+SET_DATETIME_INF+payloadsize+CS]
    ```
    ### detailed explanation of request SET_DATETIME_REQ by unix-timestamp :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```26```                         | SET_DATETIME_REQ               |                                             |
    | ```04 00```                      | payloadsize (LSB first) = 4    | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```B0 18 AF 69```                | 4 byte / 32 bit - LE unix-timestamp | = 1773082800 ^ 09.03.2026 19:00:00 GMT |
    | **end  RCP payload part**        |
    | ```17```                         | RCP checksum                   | [see](#13-rcp-checksum)


-   example by date+time string
    ```
    12:44:18.434 -> 01 26 11 00 32 36 2E 30 36 2E 30 32 20 31 32 3A 34 33
                    3A 35 30 17
                    [RCP_START+SET_DATETIME_REQ+payloadsize+payload+CS]

    12:44:18.917 <- 01 66 00 00 67
                    [RCP_START+SET_DATETIME_CNF+payloadsize+CS]

    12:44:18.920 <- 01 A6 00 00 A7
                    [+RCP_STARTSET_DATETIME_INF+payloadsize+CS]
    ```

    ### detailed explanation of request SET_DATETIME_REQ by string :

    | data (string marked by "")       | function                       | additional note                             |
    |----------------------------------|--------------------------------|---------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations) | [see](#12-rcp-structure)                    |
    | ```26```                         | SET_DATETIME_REQ               |                                             |
    | ```11 00```                      | payloadsize (LSB first) = 17   | [see](#12-rcp-structure)                    |
    | **start RCP payload part**       |
    | ```32 36 2E 30 36 2E 30 32 20 31 32 3A 34 33 3A 35 30``` | 17 byte tim7/date string | = "26.06.02 12:43:50"     |
    | **end  RCP payload part**        |
    | ```17```                         | RCP checksum                   | [see](#13-rcp-checksum)


## 2.10 RCP GET_FNNAME [0x08] : Get device calibration curve: NrOfFn,FncIdx and string 
optional get string in selected language by 1st payload byte
-   example get active calibration curve in active language
    ```
    13:30:12.346 -> 01 08 00 00 09
                    [RCP_START+GET_FNNAME_REQ+payloadsize+CS]

    13:30:12.534 <- 01 48 00 00 49
                    [RCP_START+GET_FNNAME_CNF+payloadsize+CS]

    13:30:12.537 <- 01 88 23 00 
                    1B 0B 32 38 35 67 20 52 6F 68 6B 61 66 66 65 65 20 62 
                    65 68 61 6E 64 65 6C 74 2F 67 65 73 63 68 E4 6C 74 6D
    ```
    ### detailed explanation of request GET_FNNAME_IND :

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

-   example get active calibration curve in given language
    ```
    14:13:51.390 -> 01 08 01 00 01 09
    ```
    ### detailed explanation of request GET_FNNAME_REQ :

    | data (string marked by "")       | function                        | additional note                          |
    |----------------------------------|---------------------------------|------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)  | [see](#12-rcp-structure)                 |
    | ```08```                         | GET_FNNAME_REQ                  |                                          |
    | ```01 00```                      | payloadsize (LSB first) = 01    | [see](#12-rcp-structure)                 |
    | **start RCP payload part**       |
    | ```01```                         | 1 byte language index           | = 1 : in this case english               | 
    | **end  RCP payload part**        |
    | ```09```                         | RCP checksum                    | [see](#13-rcp-checksum)
    ```
    14:13:51.557 <- 01 48 00 00 49
                    [RCP_START+GET_FNNAME_CNF+payloadsize+CS]

    14:13:51.558 <- 01 88 23 00 
                    1B 0B 32 38 35 67 20 52 61 77 20 63 6F 66 66 65 65 20 
                    70 72 6F 63 65 73 73 65 64 2F 73 68 65 6C 6C 65 64 B0
    ```
    ### detailed explanation of request GET_FNNAME_IND :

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

-   example get different calibration curve in given language
    ```
    14:27:33.813 -> 01 08 02 00 01 1A 10
    ```
    ### detailed explanation of request GET_FNNAME_REQ :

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
    ```
    14:27:34.107 <- 01 48 00 00 49
                    [RCP_START+GET_FNNAME_CNF+payloadsize+CS]

    14:27:34.108 <- 01 88 0B 00 1B 1A 52 65 66 65 72 65 6E 63 65 C8
                    [RCP_START+GET_FNNAME_IND+payloadsize+payload+CS]
    ```
    ### detailed explanation of request GET_FNNAME_IND :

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
-   example set calibration curve index to ...
    ```
    14:45:52.923 -> 01 28 01 00 14 3C
                    ------------
                    explanation:
                        01 28
                        [RCP_START+SET_FNNAME_REQ]
                        01 00
                        [payloadsize] = 1
                        14
                        [calibration curve index] = 20 : on this device ^ 'Reference'
                        3C
                        [CS]

    14:45:53.261 <- 01 68 00 00 69
                    [RCP_START+SET_FNNAME_CNF+payloadsize+CS]

    14:45:53.264 <- 01 A8 01 00 14 BC
                    ------------
                    explanation:
                        01 A8
                        [RCP_START+SET_FNNAME_REQ]
                        01 00
                        [payloadsize] = 1
                        14
                        [calibration curve index] = 20 : on this device ^ 'Reference'
                        BC
                        [CS]
    ```
-   example set function to value out of range causes error message
    ```
    ```

## 2.12 RCP GET_SNNAME [0x09] : Get device sensor name (string) : NrOfSens,FncIdx and string
optional get string in selected language by 1st payload byte and 2nd byte as custom index instead of actual selected optional get string in selected language by 1st payload byte
-   example get actual sensor in active language
    ```
    15:01:47.804 -> 01 09 00 00 08
                    [RCP_START+GET_SNNAME_REQ+payloadsize+CS]
                    
    15:01:48.112 <- 01 49 00 00 48
                    [RCP_START+GET_SNNAME_CNF+payloadsize+CS]

    15:01:48.119 <- 01 89 05 00 01 1B 46 53 33 B1
                    ------------
                    explanation:
                        01 89 
                        [RCP_START+GET_SNNAME_IND]
                        05 00 
                        [payloadsize] = 5
                        01
                        [NrOfSens] = 1
                        1B 
                        [sensor] = 27 (curve index)
                        46 53 33 
                        F  S  3
                        B1
                        [CS]

    ```
-   example get actual sensor in given language
    ```
    15:15:35.826 -> 01 09 01 00 01 08
                    ------------
                    explanation:
                        01 09 
                        [RCP_START+GET_SNNAME_REQ]
                        01 00
                        [payloadsize] = 1
                        01
                        [language index] = 1 : in this case 'en' means english
                        08
                        [CS]

    15:15:36.122 <- 01 49 00 00 48
                    [RCP_START+GET_SNNAME_CNF+payloadsize+CS]

    15:15:36.123 <- 01 89 05 00 01 1B 46 53 33 B1
                    ------------
                    explanation:
                        01 89 
                        [RCP_START+GET_SNNAME_IND]
                        05 00 
                        [payloadsize] = 5
                        01
                        [NrOfSens] = 1
                        1B 
                        [sensor] = 27 (curve index)
                        46 53 33 
                        F  S  3
                        B1
                        [CS]
    ```
-   example get different sensor in given language
    ```
    ```

## 2.13 RCP GET_FNARRAY [0x0A] : Get device function array of avaliable functions 
where in the response message the 1st byte contains NrOfFn, 2nd byte - active FncIdx 
-   example
    ```
    15:22:33.490 -> 01 0A 00 00 0B
                    [RCP_START+GET_FNARRAY_REQ+payloadsize+CS]

    15:22:33.788 -> 01 4A 00 00 4B
                    [RCP_START+GET_FNARRAY_CNF+payloadsize+CS]

    15:22:33.848 <- 01 8A 1E 00 1B 14 1B 00 01 02 03 04 05 06 07 08 09 0A 0B 
                    0C 0D 0E 0F 10 11 12 13 14 15 16 17 18 19 1A 9A
                    [RCP_START+GET_FNARRAY_IND+payloadsize+CS]
    ```

## 2.14 RCP GET_SNARRAY [0x0B] : Get device sensors array of avaliable sensors
-   example get sensor array in active language
    ```
    15:29:28.065 -> 01 0B 00 00 0A
                    [RCP_START+GET_SNARRAY_REQ+payloadsize+CS]

    15:29:28.400 <- 01 4B 00 00 4A
                    [RCP_START+GET_SNARRAY_CNF+payloadsize+CS]

    15:29:28.453 <- 01 8B 16 00 1B 14 1B 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12 9B
                    ------------
                    explanation:
                        [RCP_START+GET_SNARRAY_IND+payloadsize+CS]
    ```
-   example get sensor array in given language
    ```
    ```

## 2.15 RCP GET_DEVICEINFO [0x0C] : Get device info structure 
!!! subcommands by 1st byte are in development
-   example
    ```
    15:35:53.617 -> 01 0C 00 00 0D
                    [RCP_START+GET_DEVICEINFO_REQ+payloadsize+CS]

    15:35:53.957 <- 01 4C 00 00 4D
                    [RCP_START+GET_DEVICEINFO_CNF+payloadsize+CS]

    15:35:53.960 <- 01 8C 60 00 20 20 32 2E 33 30 31 00 68 75 6D 69 6D 65
                    74 65 72 20 20 20 33 31 39 34 00 4B 57 D6 C1 54 31 64 
                    66 66 61 66 31 00 00 00 00 00 00 00 00 00 46 53 33 5F 
                    55 53 42 5F 54 45 53 54 00 00 00 00 00 00 00 00 00 00
                    00 00 00 00 00 00 00 00 00 00 0A 00 07 1B 14 01 1B 04
                    03 01 00 00 07 64 C9 51 1E 0F 22
                    [RCP_START+GET_DEVICEINFO_IND+payloadsize+payload+CS]
    ```
    ### detailed explanation of response :

    | data (string marked by "")       | function                             | additional note                           |
    |----------------------------------|--------------------------------------|-------------------------------------------|
    | ```01```                         | [RCP_START](#11-abbreviations)       | [see](#12-rcp-structure)                  |
    | ```8C```                         | GET_DEVICEINFO_IND                   | indication of GET_DEVICEINFO_REQ          |
    | ```60 00 ```                     | payloadsize (LSB first) = 96         | [see](#12-rcp-structure)                  |
    | **start RCP payload part**       |
    | ```20 20 32 2E 33 30 31 00```    | 7 bytes revision, string             | = " 2.301" + 00                           |
    | ```68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 39 34 00``` | 17 byte serialnumber, string | = "humimeter   3194" + 00 |
    | ```4B```                         | 1 byte MCU signature ='K'            | [see](#14-1-byte-mcu-signature)           |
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
    | ```64```                         | 1 byte Battery level in percent      | = 100% : range 0-100%                     |
    | ```C9 51```                      | 2 byte / int16 LE Battery Level      | = 20937 / 4096 = 5.112 V                  |
    | ```1E```                         | 1 byte max display contrast          | = 30                                      |
    | ```0F```                         | 1 byte display contrast              | = 15 : range 0-max display contrast       |
    | **end  RCP payload part**        |
    | ```22```                         | RCP checksum                         | [see](#13-rcp-checksum)

## 2.16 GET_LSTIDX [0x0D] : Get LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx
!!! subcommands by 1st byte are in development
-   example - to be documented later
    ```
    [GET_LSTIDX_REQ]
    [GET_LSTIDX_CNF]
    [GET_LSTIDX_INF]
    ```

## 2.17 SET_LSTIDX [0x2D] : set LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx
the 1st byte contains the index and 2nd byte contains the value
-   example - to be documented later
    ```
    [SET_LSTIDX_REQ]
    [SET_LSTIDX_CNF]
    [SET_LSTIDX_INF]
    ```
## 2.18 GET_VARS [0x0E] : Get m2h-variable Var or the whole Var-Array via sorted pVars
or only a single value if payload-size = 1
-   example - to be documented later
    ```
    [GET_VARS_REQ]
    [GET_VARS_CNF]
    [GET_VARS_INF]
    ```
<br>

# 3. CLI Protocol (means Command Line Interface)
This is the legacy protocol for communicating with HMC1 and HMC2 sensor devices.  
It is ASCII based and also uses some control caracters like:

| abbreviation | description       | hexadecimal |
|--------------|-------------------|-------------|
|   \<SOH>     | Start of Heading  |    0x01     |
|   \<STX>     | Start of Text     |    0x02     |
|   \<ENQ>     | Enquiry           |    0x05     |
|   <\t>       | Tabulator         |    0x09     |
|   <\n>       | Line Feed         |    0x0A     |
|   <\r>       | Carriage Return   |    0x0D     |

Command responds are normally introduced by a Tag-marker that is followed by
a value. The messages are generally secured by a checksum.  

A host->device command introduced by '&' character also selects the used uart for commands - specially for uarts that not the default command interfaces (i.e bluetooth). The default uart (normally usb-uart) is selected after power up.

## 3.1 CLI checksum calculation
The checksum is stored in word (16 bit).  
To calculate it you have to acummulate all character (bytes) of your command line to send (or receive) exept the checksum and its tag '&T' ('&C' only on LF-TD devices). Afterwards XOR the sum with FFFF.

## 3.2. CLI Ping short '&' (without Serialnumber)
- hmc2 in CLI-Mode @ Bluetooth and UART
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

- example @ AMP500_M6 ( = device with LOG_SERIENNR Startstring : "SN: " )
    ```
    10:14:51.293 -> 26 6D
                    "&m"

    10:14:51.570 <- 26 6D
                    "&m"

    10:14:51.630 <- 26 53 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20 20 34 34 30 35 09
                    26 46 20 32 2E 34 26 54 20 33 34 2E 30 B0 26 54 46 37 45 32 0D 0A
                    "&SSN: emco        4405<\t>&F 2.4&T 34.0°&TF7E2<\r><\n>"
    ```
    ### detailed  explanation:
    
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


## 3.3. CLI Command Measure long '&M'

! note that the tags and values vary on different devices !

- example @ AMP500_M6 ( = device with LOG_SERIENNR Startstring : "SN: " )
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
    ### detailed  explanation:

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


#### Table of Contents

- [Requirements](#requirements)
- [Indent](#indent)
- [Center](#center)
- [Color](#color)