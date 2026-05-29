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
- ❌ get last measured values (Logs)
- ❌ clear last measured and stored values (Logs)
- ❌ clear all measured and stored values (Logs)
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

# 1.Proctocol Structure
- 1 byte start byte : RCP_STX = 0x01 (to not collide with WESPP)
- 1 byte payload size
- 1 byte command (2 bits for message type)
- n bytes payload
- 1 bytes checksum (xor, startvalue=0 - same as in wuerth proteus3)

<br><br>

# 2.RCP Commands

## 2.1 PING_REQ [0x00] : Protocol long - Detection (Ping + '%' / Ping + '&&%')
- CLI-Mode @ Bluetooth: 
    -> HEX:"25 01 00 00 00 01"<br>
        HEX:"25" = '%' (^Serialnumber only)<br>
        HEX:"01 00 00 00 01" 0x01 0x00 0x00 0x00 0x01 = PING_REQ<br>
    <- HEX:"26 26 53 4E 3A 20 65 6D 63 6F 20 20 20 20 20 20 20 20 34 34 30 35 09"<br>
        (&&SN: emco        4405<9>)
- CLI-Mode @ UART: HEX:"26 26 25 01 00 00 00 01"<br>
    HEX:"26" = '& (^activate CMD)<br>
    HEX:"26" = '& (^send CMD)<br>
    HEX:"25" = '%' (^Serialnumber only)<br>
    HEX:"01 00 00 00 01" 0x01 0x00 0x00 0x00 0x01 = PING_REQ<br>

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
## GET_STATUS_REQ [0x01] : only responses - no function implemted yet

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

## SYSCMD_REQ [0x20] : System command with sub-commands

### RcpSubSysCmdReset [0x00] : Hard Reset of HMC via watchdog
-   example:
    ```
    15:46:55.687 -> 01 20 01 00 00 20
                    [SYSCMD_REQ + RcpSubSysCmdReset]
    15:46:56.003 <- 01 60 01 00 00 60
                    [SYSCMD_CNF + RcpSubSysCmdReset]
    15:46:56.010 <- 01 A0 01 00 00 A0
                    [SYSCMD_IND + RcpSubSysCmdReset]
    ```

### RcpSubSysCmdPowerOff [0x01] : Power off HMC (same as pressing power-button)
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

### RcpSubSysCmdContrast [0x02] : set display contrast of HMC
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

### RcpSubSysCmdAdjust [0x03] : run adjust on HMC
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
### RcpSubSysCmdExitList [0x04] : exit from lists or adjust menues
    ```
    16:25:53.033 -> 01 20 01 00 04 24
                    [SYSCMD_REQ + RcpSubSysCmdExitList]
    16:25:53.686 <- 01 60 01 00 04 64
                    [SYSCMD_CNF + RcpSubSysCmdExitList]
    16:25:53.688 <- 01 A0 01 00 04 A4
                    [SYSCMD_IND + RcpSubSysCmdExitList]
    ```

### all other RcSubSys-commands [0x05-0xff] : no respond by HMC

## GET_MEASUREMENT [0x03] : Get device measurement extended string
same string as (new) CLI-command '&M' with is a extended
version of the CLI-command '&n'
-   example with payloadsize=0 on FS3 Device :
    ```
    17:01:12.398 -> 01 03 00 00 02
                    [RCP_STX+GET_MEASUREMENT_REQ]
    17:01:12.736 <- 01 43 00 00 42
                    [RCP_STX+GET_MEASUREMENT_CNF]
    17:01:12.739 <- 01 83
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
                    e  f  e  r  e  n  z  &  T  E  D  5  4       [CS]
    ```

## GET_LANGUAGE [0x04] : Get device language array + device language
-   example with payloadsize=0 on FS3 Device :
    ```
    17:18:24.195 -> 01 04 00 00 05
                    [RCP_STX+GET_LANGUAGE_REQ]
    17:18:24.570 <- 01 44 00 00 45
                    [RCP_STX+GET_LANGUAGE_CNF]
    17:18:24.571 <- 01 84 
                    [RCP_STX+GET_LANGUAGE_IND]
                    16 00 
                    [payloadsize]
                    0A 
                    [number of avaliable languages]
                    00
                    [active language (index)]
                    64 65 65 6E 66 72 69 74 65 73 70 74 63 7A 70 6C 3F 3F 72 75 
                    d  e  e  n  f  r  i  t  e  s  p  t  c  z  p  l  ?  ?  r  u
                    [2-char language code - ISO 639-1, except international = ?? ]
                    8A
                    [CS]
    ```

## SET_LANGUAGE [0x24] : Set device device language
-   example
    ```
    17:32:05.769 -> 01 24 
                    [RCP_STX+SET_LANGUAGE]
                    01 00 
                    [payloadsize]
                    01
                    [language index - in this case for 'en' ^ english]
                    25
                    [CS]
    17:32:06.099 <- 01 64 00 00 65
                    [RCP_STX+SET_LANGUAGE_CNF+payloadsize+CS]
    17:32:06.101 <- 01 A4 00 00 A5
                    [RCP_STX+SET_LANGUAGE_IND+payloadsize+CS]
    ```

## GET_FNNAME [0x08] : Get device function: NrOfFn,FncIdx and string 
optional get string in selected language by 1st payload byte
-   example get actual function in active language
    ```
    ```
-   example get actual function in given language
    ```
    ```
-   example get different function in given language
    ```
    ```

## SET_FN [0x28]: Set device function by index (=1st payload byte)
optional get string in selected language by 1st payload byte
-   example set function to ...
    ```
    ```
-   example set function to value out of range causes error message
    ```
    ```
## GET_SNNAME [0x09] : Get device sensor name (string) : NrOfSens,FncIdx and string
optional get string in selected language by 1st payload byte and 2nd byte as custom index instead of actual selected optional get string in selected language by 1st payload byte
-   example get actual sensor in active language
    ```
    ```
-   example get actual sensor in given language
    ```
    ```
-   example get different sensor in given language
    ```
    ```
## GET_SNARRAY [0x0B] : Get device sensors array of avaliable sensors
-   example get sensor array in active language
    ```
    ```
-   example get sensor array in given language
    ```
    ```

## GET_FNARRAY [0x0A] : Get device function array of avaliable functions 
where in the response message the 1st byte contains NrOfFn, 2nd byte - active FncIdx 
-   example
    ```
    ```

## GET_DATETIME [0x06] : Get date+time as unix-timestamp and string
-   example
    ```
    [GET_DATETIME_CNF]
    [GET_DATETIME_INF]
    ```

## SET_DATETIME [0x26] : Set date+time via unix-timestamp or string
-   example by unix-timestamp
    ```
    [SET_DATETIME_CNF]
    [SET_DATETIME_INF]
    ```
-   example by date+time string
    ```
    [SET_DATETIME_CNF]
    [SET_DATETIME_INF]
    ```

## GET_DEVICEINFO [0x0C] : Get device info structure 
!!! subcommands by 1st byte are in development
-   example
    ```
    [GET_DEVICEINFO_CNF]
    [GET_DEVICEINFO_INF]
    ```

## GET_LSTIDX [0x0D] : Get LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx
!!! subcommands by 1st byte are in development
-   example
    ```
    [GET_LSTIDX_CNF]
    [GET_LSTIDX_INF]
    ```

## SET_LSTIDX [0x2D] : set LstIdx/LstIdxArr (m2h-parameters/settings) sorted in pLstIdx
the 1st byte contains the index and 2nd byte contains the value
-   example
    ```
    [SET_LSTIDX_CNF]
    [SET_LSTIDX_INF]
    ```
## GET_VARS [0x0E] : Get m2h-variable Var or the whole Var-Array via sorted pVars
or only a single value if payload-size = 1
-   example
    ```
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
