# RCP Protocol (Command Interface) - !!! draft !!!

## Requirements
- fast + efficient
- checksum
- binary format
- (framecounter for bigger messages - not implemented!)
- supports bluetooth wuespp (Proteus III)

## Supported Commands
- ✅ get device information
- ✅ switch between old and new protocol
- ✅ get characteristic curves
- ✅ selection of characteristic curves
- ✅ execute adjust (offset ?)
- ✅ get actual measured values (display)
- ✅ send after action (auto-send / "Online Senden") - Log
- ❌ starting of measurement
- ❌ get last measured values - Logs
- ❌ clear last measured and stored values - Logs
- ❌ clear all measured and stored values - Logs
- ❌ lock keys for display menu
- ❌ unklock lock keys for display menu
- ❌ enable/disable auto-send function 
- ✅ get and set date + time (seconds since 1970 : [unixtimestamp](https://www.unixtimestamp.com))
- ✅ get and set date + time by string (formating as with "&d" command "yy.mm.dd HH:MM:SS")
- ✅ get and set display menu language
- ✅ get battery/accumulator charge condition in 25% steps

## Whishlist
- 〰️ remote Power Up+Down (EMCO) - Uart only
- ✅ auto-send of measured values without request (Bluetooth)
- ✅ encapsulated old measurement commandos for easy migration 

<br><br>

## 1. General
There are four differerent message groups.
- Requeset<br>
    - does request data 
    - or triggers an action (i.e. powerdown, reset ...)

- Conformation<br>
    - instantly feedback, that the request has been recognized

- Indication or response<br>
    - acknowledge for executing the triggered action
    - indication of device triggered event (not implemented now)
    - responding requested data

- Error
    - responding on request with erroneous format or data
    - responding on actions that failed

<br>

## 1.1 Abbreviations

| Abbreviation   | Name                       |  Description                               |
|----------------|----------------------------|--------------------------------------------|
| CS             | checksum                   |                                            |
| LE             | little endian              |                                            |
| CLI            | command line interface     | classic hmc protocol                       |
| RCP            | remote control protocol    | new hmc protocol described in this docu    |
| RCP_STX        | startbyte                  | start/header byte for rcp (allways 0x01)   |

<br><br>

## 1.2 Proctocol Structure

| Start signal | Command | Length               | Payload      | Checksum |
|--------------|---------|----------------------|--------------|----------|
|    0x01      | 1 byte  | 2 Bytes (LSB first ) | Length Bytes | 1 Byte   |

- 1 byte start/header byte : RCP_STX = 0x01 (to not collide with WESPP)
- 1 byte command (upper 2 bits for message type)
- 2 byte length, 16 bit lsb first
- n bytes payload, variable length - depends on command
- 1 bytes checksum (xor, startvalue=0 - same as in wuerth proteus3)
    - example: 0x01 ^ command ^ length ^ payload = Checksum

<br>

# 2.RCP Commands

## 2.1 PING_REQ [0x00] : fast connection test or protocol detection

### 2.2.1 Protocol short - fast connection test
- example plain (short) command - without serial number
    ```
    14:45:12.242 -> 01 00 00 00 01  
                    [RCP_STX+PING_REQ+payloadsize+CS]

    14:45:12.577 <- 01 40 00 00 41
                    [RCP_STX+PING_CNF+payloadsize+CS]

    14:45:12.579 <- 01 80 00 00 81 
                    [RCP_STX+PING_IND+payloadsize+CS]
    ```


 ### 2.2.2 Protocol long - detection with serial number (Ping + '%' / Ping + '&&%')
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
                    01 00   = RCP_STX+PING_REQ
                    00 00   = 0  : payloadsize
                    01      = CS : 01^00^00^00
    14:45:42.937 <- 26 26 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20 20 34 34 30 35 09
                    &  &  S  N  :     e  m  c  o                          4  4  0  5 \x09
    ```
- CLI-Mode @ UART
    ```
    14:45:12.242 -> 26 26 25 01 00 00 00 01
                    26      = '&' : activate CMD
                    26      = '&' : send CMD
                    25      = '%' : CLI command for serialnumber only
    14:45:42.937 <- 01 00 00 00 01
                    " 0x01 0x00 0x00 0x00 0x01 = PING_REQ<br>
    ```


## 2.2 GET_STATUS_REQ [0x01] : only responses - no function implemted yet

### payloadsize=0:
-   example with payloadsize=0:
    ```
    16:56:09.973 -> 01 01 00 00 00
                    [RCP_STX+GET_STATUS_REQ]

    16:56:10.152 -> 01 41 00 00 40
                    [RCP_STX+GET_STATUS_CNF]

    16:56:10.154 -> 01 81 00 00 80
                    [RCP_STX+GET_STATUS_IND]
    ```

### 2.3 SYSCMD_REQ [0x20] : System command with sub-commands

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

## 2.4 SET_CMDMODE [0x22] : Set device command-mode
-   example : set to CLI mode
    ```
    08:54:29.682 -> 01 22 01 00 00 22
                    [RCP_STX+SET_CMDMODE_REQ]
    08:54:30.073 <- 01 62 00 00 63
                    [RCP_STX+SET_CMDMODE_CNF]
    08:54:30.546 <- 01 A2 01 00 00 A2
                    [RCP_STX+SET_CMDMODE_IND]
    ```
-   example : set to RCP mode - mostly you have to send the command two times<br>
    !!! Note that this command is only accepted / processed in main-menu like all other 'CLI'-commands
    ```
    08:59:26.973 -> 01 22 01 00 01 23
                    [RCP_STX+SET_CMDMODE_REQ]
    08:59:27.190 <- 01 62 00 00 63
                    [RCP_STX+SET_CMDMODE_CNF]
    08:59:27.670 <- 01 A2 01 00 01 A3
                    [RCP_STX+SET_CMDMODE_IND]
    ```

## 2.5 GET_MEASUREMENT [0x03] : Get device measurement extended string
same string as (new) CLI-command '&M' with is a extended
version of the CLI-command '&n'
-   example with payloadsize=0 on FS3 Device :
    ```
    17:01:12.398 -> 01 03 00 00 02
                    [RCP_STX+GET_MEASUREMENT_REQ]

    17:01:12.736 <- 01 43 00  00 42
                    [RCP_STX+GET_MEASUREMENT_CNF]

    17:01:12.739 <- 01 83 4F 00 
                    26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 
                    39 34 09 26 46 37 39 2E 38 26 54 20 32 38 2E 30
                    B0 26 44 32 36 2E 30 35 2E 32 37 20 31 36 3A 32
                    39 3A 35 38 26 58 46 53 33 26 6E 31 41 26 4E 52
                    65 66 65 72 65 6E 7A 26 54 45 44 35 34 0D 0A 6F
                    ------------
                    explanation:
                        01 83
                        [RCP_STX+GET_MEASUREMENT_IND]
                        4F 00 
                        [payloadsize]
                        26 53 68 75 6D 69 6D 65 74 65 72 20 20 20 33 31
                        &  S  h  u  m  i  m  e  t  e  r           3  1
                        39 34 09 26 46 37 39 2E 38 26 54 20 32 38 2E 30
                        9  4     &  F  7  9  .  8  &  T     2  8  .  0
                        B0 26 44 32 36 2E 30 35 2E 32 37 20 31 36 3A 32
                        °  &  D  2  6  .  0  5  .  2  7     1  6  :  2
                        39 3A 35 38 26 58 46 53 33 26 6E 31 41 26 4E 52
                        9  :  5  8  &  X  F  S  3  &  n  1  A  &  N  R
                        65 66 65 72 65 6E 7A 26 54 45 44 35 34 0D 0A 6F
                        e  f  e  r  e  n  z  &  T  E  D  5  4       
                        6F
                        [CS]
    ```

## 2.6 GET_LANGUAGE [0x04] : Get device language array + device language
-   example with payloadsize=0 on FS3 Device :
    ```
    17:18:24.195 -> 01 04 00 00 05
                    [RCP_STX+GET_LANGUAGE_REQ]

    17:18:24.570 <- 01 44 00 00 45
                    [RCP_STX+GET_LANGUAGE_CNF]

    17:18:24.571 <- 01 84 16 00 0A 00 64 65 65 6E 66 72 69 74 65 73 70 74 63 7A 70 6C 3F 3F 72 75 8A
                    ------------
                    explanation:
                        01 84 
                        [RCP_STX+GET_LANGUAGE_IND]
                        16 00 
                        [payloadsize]
                        0A 
                        [number of avaliable languages]
                        00
                        [active language (array index)]
                        64 65 65 6E 66 72 69 74 65 73 70 74 63 7A 70 6C 3F 3F 72 75 
                        d  e  e  n  f  r  i  t  e  s  p  t  c  z  p  l  ?  ?  r  u
                        [2-char language code - ISO 639-1, except international = ?? ]
                        8A
                        [CS]
    ```

## 2.7 SET_LANGUAGE [0x24] : Set device device language
-   example
    ```
    17:32:05.769 -> 01 24 01 00 01 25
                    ------------
                    explanation:
                        01 24 
                        [RCP_STX+SET_LANGUAGE_REQ]
                        01 00 
                        [payloadsize]
                        01
                        [language array index - in this case for 'en' ^ english]
                        25
                        [CS]
    17:32:06.099 <- 01 64 00 00 65
                    [RCP_STX+SET_LANGUAGE_CNF+payloadsize+CS]

    17:32:06.101 <- 01 A4 00 00 A5
                    [RCP_STX+SET_LANGUAGE_IND+payloadsize+CS]
    ```

## 2.8 GET_DATETIME [0x06] : Get date+time as unix-timestamp and string
-   example
    ```
    09:05:44.438 -> 01 06 00 00 07
                    [RCP_STX+GET_DATETIME_REQ+payloadsize+CS]

    09:05:44.773 <- 01 46 00 00 47
                    [RCP_STX+GET_DATETIME_CNF+payloadsize+CS]

    09:05:44.774 <- 01 86 16 00 45 C2 1A 6A 32 36 2E 30 35 2E 33 30 20 31
                    30 3A 35 36 3A 30 35 00 43
                    ------------
                    explanation:
                        01 86 
                        [RCP_STX+GET_DATETIME_IND]
                        16 00 
                        [payloadsize]
                        45 C2 1A 6A
                        [unix-timestamp 32 bit - LE] = 1780138565 ^ 30.06.2026 10:56:05 GMT
                        32 36 2E 30 35 2E 33 30 20 31 30 3A 35 36 3A 30 35 00
                        [string zero terminated] = 26.05.30 10:56:05
                        43
                        [CS]
    ```

## 2.9 SET_DATETIME [0x26] : Set date+time via unix-timestamp or string
-   example by unix-timestamp
    ```
    09:20:07.995 -> 01 26 04 00 B0 18 AF 69 4D
                    ------------
                    explanation:
                        01 26
                        [RCP_STX+GET_DATETIME_CNF] 
                        04 00
                        [payloadsize] = 4
                        B0 18 AF 69
                        [unix-timestamp 32 bit - LE] = 1773082800 ^ 09.03.2026 19:00:00 GMT
                        4D
                        [CS]

    09:20:08.364 <- 01 66 00 00 67 
                    [RCP_STX+SET_DATETIME_CNF+payloadsize+CS]

    09:20:08.367 <- 01 A6 00 00 A7 
                    [RCP_STX+SET_DATETIME_INF+payloadsize+CS]
    ```
-   example by date+time string
    ```
    12:44:18.434 -> 01 26 11 00 32 36 2E 30 36 2E 30 32 20 31 32 3A 34 33 3A 35 30 17
                    ------------
                    explanation:
                        01 26 
                        [RCP_STX+GET_DATETIME_CNF]
                        11 00 
                        [payloadsize] = 4
                        32 36 2E 30 36 2E 30 32 20 31 32 3A 34 33 3A 35 30 
                        2  6  .  0  6  .  0  2     1  2  :  4  3  :  5  0
                        17
                        [CS]

    12:44:18.917 <- 01 66 00 00 67
                    [RCP_STX+SET_DATETIME_CNF+payloadsize+CS]

    12:44:18.920 <- 01 A6 00 00 A7
                    [+RCP_STXSET_DATETIME_INF+payloadsize+CS]
    ```

## 2.10 GET_FNNAME [0x08] : Get device characteristic curve: NrOfFn,FncIdx and string 
optional get string in selected language by 1st payload byte
-   example get active characteristic curve in active language
    ```
    13:30:12.346 -> 01 08 00 00 09
                    [RCP_STX+GET_FNNAME_REQ+payloadsize+CS]

    13:30:12.534 <- 01 48 00 00 49
                    [RCP_STX+GET_FNNAME_CNF+payloadsize+CS]

    13:30:12.537 <- 01 88 23 00 
                    1B 0B 32 38 35 67 20 52 6F 68 6B 61 66 66 65 65 20 62 
                    65 68 61 6E 64 65 6C 74 2F 67 65 73 63 68 E4 6C 74 6D
                    ------------
                    explanation:
                        01 88 
                        [RCP_STX+GET_FNNAME_IND]
                        23 00 
                        [payloadsize] = 35
                        1B 
                        [NrOfFn] = 27 : number of all characteristic curves + sensors
                        0B 
                        [active characteristic curve] = 11
                        32 38 35 67 20 52 6F 68 6B 61 66 66 65 65 20 62 
                        2  8  5  g     R  o  h  k  a  f  f  e  e     b 
                        65 68 61 6E 64 65 6C 74 2F 67 65 73 63 68 E4 6C 74
                        e  h  a  n  d  e  l  t  /  g  e  s  c  h  ä  l  t"
                        6D
                        [CS]
    ```
-   example get active characteristic curve in given language
    ```
    14:13:51.390 -> 01 08 01 00 01 09
                    ------------
                    explanation:
                        01 08 
                        [RCP_STX+GET_FNNAME_REQ]
                        01 00
                        [payloadsize] = 1
                        01 
                        [language index] = 1 : in this case 'en' means english
                        09
                        [CS]

    14:13:51.557 <- 01 48 00 00 49
                    [RCP_STX+GET_FNNAME_CNF+payloadsize+CS]

    14:13:51.558 <- 01 88 23 00 
                    1B 0B 32 38 35 67 20 52 61 77 20 63 6F 66 66 65 65 20 
                    70 72 6F 63 65 73 73 65 64 2F 73 68 65 6C 6C 65 64 B0
                    ------------
                    explanation:
                        01 88 
                        [RCP_STX+GET_FNNAME_REQ]
                        23 00 
                        [payloadsize] = 35
                        1B 
                        [NrOfFn] = 27 : number of all characteristic curves + sensors
                        0B 
                        [active characteristic curve] = 11
                        32 38 35 67 20 52 61 77 20 63 6F 66 66 65 65 20 
                        2  8  5  g     R  a  w     c  o  f  f  e  e 
                        70 72 6F 63 65 73 73 65 64 2F 73 68 65 6C 6C 65 64 
                        p  r  o  c  e  s  s  e  d  /  s  h  e  l  l  e  d
                        B0
                        [CS]

    ```
-   example get different characteristic curve in given language
    ```
    14:27:33.813 -> 01 08 02 00 01 1A 10
                    ------------
                    explanation:
                        01 08 
                        [RCP_STX+GET_FNNAME_REQ]
                        01 00
                        [payloadsize] = 2
                        01 
                        [language index] = 1 : in this case 'en' means english
                        1A
                        [characteristic curve index] = 26
                        10
                        [CS]

    14:27:34.107 <- 01 48 00 00 49
                    [RCP_STX+GET_FNNAME_CNF+payloadsize+CS]

    14:27:34.108 <- 01 88 0B 00 1B 1A 52 65 66 65 72 65 6E 63 65 C8
                    ------------
                    explanation:
                        01 88 
                        [RCP_STX+GET_FNNAME_REQ]
                        0B 00 
                        [payloadsize] = 11
                        1B 
                        [NrOfFn] = 27 : number of all characteristic curves + sensors
                        1A 
                        [active characteristic curve] = 26
                        52 65 66 65 72 65 6E 63 65 
                        R  e  f  e  r  e  n  c  e
                        C8
                        [CS]
                        
    ```

## 2.11 SET_FN [0x28]: Set device characteristic curve by index (=1st payload byte)
-   example set characteristic curve index to ...
    ```
    14:45:52.923 -> 01 28 01 00 14 3C
                    ------------
                    explanation:
                        01 28
                        [RCP_STX+SET_FNNAME_REQ]
                        01 00
                        [payloadsize] = 1
                        14
                        [characteristic curve index] = 20 : on this device ^ 'Reference'
                        3C
                        [CS]

    14:45:53.261 <- 01 68 00 00 69
                    [RCP_STX+SET_FNNAME_CNF+payloadsize+CS]

    14:45:53.264 <- 01 A8 01 00 14 BC
                    ------------
                    explanation:
                        01 A8
                        [RCP_STX+SET_FNNAME_REQ]
                        01 00
                        [payloadsize] = 1
                        14
                        [characteristic curve index] = 20 : on this device ^ 'Reference'
                        BC
                        [CS]
    ```
-   example set function to value out of range causes error message
    ```
    ```

## 2.12 GET_SNNAME [0x09] : Get device sensor name (string) : NrOfSens,FncIdx and string
optional get string in selected language by 1st payload byte and 2nd byte as custom index instead of actual selected optional get string in selected language by 1st payload byte
-   example get actual sensor in active language
    ```
    15:01:47.804 -> 01 09 00 00 08
                    [RCP_STX+GET_SNNAME_REQ+payloadsize+CS]
                    
    15:01:48.112 <- 01 49 00 00 48
                    [RCP_STX+GET_SNNAME_CNF+payloadsize+CS]

    15:01:48.119 <- 01 89 05 00 01 1B 46 53 33 B1
                    ------------
                    explanation:
                        01 89 
                        [RCP_STX+GET_SNNAME_IND]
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
                        [RCP_STX+GET_SNNAME_REQ]
                        01 00
                        [payloadsize] = 1
                        01
                        [language index] = 1 : in this case 'en' means english
                        08
                        [CS]

    15:15:36.122 <- 01 49 00 00 48
                    [RCP_STX+GET_SNNAME_CNF+payloadsize+CS]

    15:15:36.123 <- 01 89 05 00 01 1B 46 53 33 B1
                    ------------
                    explanation:
                        01 89 
                        [RCP_STX+GET_SNNAME_IND]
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

## 2.13 GET_FNARRAY [0x0A] : Get device function array of avaliable functions 
where in the response message the 1st byte contains NrOfFn, 2nd byte - active FncIdx 
-   example
    ```
    15:22:33.490 -> 01 0A 00 00 0B
                    [RCP_STX+GET_FNARRAY_REQ+payloadsize+CS]

    15:22:33.788 -> 01 4A 00 00 4B
                    [RCP_STX+GET_FNARRAY_CNF+payloadsize+CS]

    15:22:33.848 <- 01 8A 1E 00 1B 14 1B 00 01 02 03 04 05 06 07 08 09 0A 0B 
                    0C 0D 0E 0F 10 11 12 13 14 15 16 17 18 19 1A 9A
                    [RCP_STX+GET_FNARRAY_IND+payloadsize+CS]
    ```

## 2.14 GET_SNARRAY [0x0B] : Get device sensors array of avaliable sensors
-   example get sensor array in active language
    ```
    15:29:28.065 -> 01 0B 00 00 0A
                    [RCP_STX+GET_SNARRAY_REQ+payloadsize+CS]

    15:29:28.400 <- 01 4B 00 00 4A
                    [RCP_STX+GET_SNARRAY_CNF+payloadsize+CS]

    15:29:28.453 <- 01 8B 16 00 1B 14 1B 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12 9B
                    ------------
                    explanation:
                        [RCP_STX+GET_SNARRAY_IND+payloadsize+CS]
    ```
-   example get sensor array in given language
    ```
    ```

## 2.15 GET_DEVICEINFO [0x0C] : Get device info structure 
!!! subcommands by 1st byte are in development
-   example
    ```
    15:35:53.617 -> 01 0C 00 00 0D
                    [RCP_STX+GET_DEVICEINFO_REQ+payloadsize+CS]

    15:35:53.957 <- 01 4C 00 00 4D
                    [RCP_STX+GET_DEVICEINFO_CNF+payloadsize+CS]

    15:35:53.960 <- 01 8C 60 00 20 20 32 2E 33 30 31 00 68 75 6D 69 6D 65
                    74 65 72 20 20 20 33 31 39 34 00 4B 57 D6 C1 54 31 64 
                    66 66 61 66 31 00 00 00 00 00 00 00 00 00 46 53 33 5F 
                    55 53 42 5F 54 45 53 54 00 00 00 00 00 00 00 00 00 00
                    00 00 00 00 00 00 00 00 00 00 0A 00 07 1B 14 01 1B 04
                    03 01 00 00 07 64 C9 51 1E 0F 22
                    ------------
                    explanation:
                        01 8C
                        [RCP_STX+GET_DEVICEINFO_IND]
                        60 00
                        [payloadsize] = 96
                        20 20 32 2E 33 30 31 00
                        [Revision] : 8 byte string = "  2.301\x0"
                        68 75 6D 69 6D 65 74 65 72 20 20 20 33 31 39 34 00
                        [Serialnumber] : 17 byte string = "humimeter   3194\x0"
                        4B 
                        [MCU signature char] : 1 byte = 'K'
                        57 D6 C1 54 
                        [Device ID] : 04 bytes / 32bit = 0x54C1D657
                        31 64 66 66 61 66 31 00 00 00 00 00 00 00 00 00
                        [git-hash] : 16 byte string = "1dffaf1" filled up with 0x00
                        46 53 33 5F 55 53 42 5F 54 45 53 54 00 00 00 00 
                        00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
                        [m2h name] : 32 byte string = "FS3_USB_TEST" filled up with 0x00
                        0A
                        [sNrOfLanguages] : 1 byte = 10 languages (default on most devives)
                        00
                        [dLanguage] : 1 byte = 0 language index
                        07 
                        [sNrOfCheckFunctions] : 1 byte = 7
                        1B 
                        [NrOfFunctions] : 1 byte = 27
                        14 
                        [dFunction] : 1 byte = 20 (active characteristic curve)
                        01 
                        [sNrOfSensors] : 1 byte = number of supported sensors
                        1B 
                        [dSensor] : 1 byte = sensor index + NrOfFunctions
                        04
                        sMaxNrOfFncs
                        03
                        sMaxNrOfSens 
                        01 
                        sMaxOfModes
                        00 
                        dUserLevel
                        00 
                        IsAdmin
                        07 
                        [BTStatus]
                        64 
                        [Battery level percent] : 1 byte (range 0-100%)
                        C9 51 
                        [Battery Level] : 2 byte / int16 = 20937 / 4096 = 5.112 V 
                        1E
                        [max display contrast] : 1 byte = 30
                        0F
                        [display contrast] : 1 byte (range 0-max) = 15
                        22
                        [CS]

    ```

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

<br><br>

# 3. CLI Ping short (without Serialnumber)
- hmc2 in CLI-Mode @ Bluetooth and UART
    ```
    14:45:42.622 -> 26 25
                    &  %
    14:45:42.937 <- 26 25
                    &  % 
    ```
- hmc2 in CLI-Mode @ Bluetooth and UART
    ```
    14:45:42.622 -> 26 25
                    &  %                                                              
    xx:xx:xx.xxx : no response from hmc !
    
    ```
