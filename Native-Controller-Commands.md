A command cmd preceded by "native", such as native &lt;cmd&gt; \[args\] will be interpreted as a native detector controller command. A native command is a command which is "native" or inherent to the particular detector controller and is sent directly to the controller using the controller's specific syntax.

This functionality is illustrated by the green box in Figure 1. Although the figure shows a path completely circumventing the detector controller server, they are certainly received by the server; this is meant to illustrate that these commands have no corresponding "handling" function and are passed directly to the controller by the server and any return value comes directly from the controller. Other than proper formatting, the server does not interact with the command nor the return value.

In particular for the AstroCam controller, when the server returns DONE or ERROR that indicates the server's success or failure to send the command and receive a return value only. Therefore it is entirely possible for a native command to return an error and the server still report "DONE " (as opposed to "ERROR"). The client must examine the controller's return value to determine whether the controller returned an error or not.

Since the server does not interact with native commands or their return values, this means that if a native command is sent which changes the image dimensions, for example, then the server would not know about the new dimensions. Therefore, it's possible to produce undesirable behavior and in general, use of native commands is typically limited for use by detector engineers for engineering and testing purposes. However, in some cases (such as the three query-only native Archon commands outlined in §7.1.1, §0, §7.1.3) native commands might be very useful for reading values directly from the controller which might be needed for a FITS header. Stated another way, query-only native commands are safe to use, while native commands that cause a change in the controller should be used with extreme caution.

For the STA/Archon controller (§7.1), the server will add the required preamble and check only whether or not the return value contained an error. For the ARC (Leach) controller (§7.2), the server will enforce only that the maximum number of arguments is not exceeded, and that the command has exactly 3 letters.

## STA/Archon

This section is not meant to be an exhaustive list of Archon commands but only an example, and will list the three native query-only commands that might be of value for most users. Please see the Communications section of the Archon manual for additional details.

Commands to the Archon controller are of the form:

**\>xx**COMMAND

Commands begin with a greater-than symbol, followed by a two hexadecimal digit reference number, followed by the command itself, and terminated with a newline character ("\\n" or ASCII 10, 0x0A). _The detector controller server creates all of this preamble (_**_in blue_**_) for the user; the user need only to send_ COMMAND _to the server_.

Archon's response to this command will be tagged with the supplied hexadecimal reference number xx. The server will verify that a response with the corresponding reference was received and will return that response to the user. Lengthy responses will be sent to the async message port only, in a format suitable for parsing by client applications.

The example commands described here are FRAME,STATUS,SYSTEM.

### FRAME

The output from the native FRAME command is written to the async message port in the following format, minus the comments in grey:

FRAME:BEGIN

FRAME:TIMER=_x_ ; Current hexadecimal 64-bit internal timer

FRAME:RBUF=_d_ ; Current buffer number locked for reading

FRAME:WBUF=_d_ ; Current buffer number locked for writing

FRAME:BUF_n_SAMPLE=_d_ ; Buffer _n_ sample mode, 0: 16 bit, 1: 32 bit

FRAME:BUF_n_COMPLETE=_d_ ; Buffer _n_ complete, 1: buffer ready to read

FRAME:BUF_n_MODE=_d_ ; Buffer _n_ mode, 0: top, 1: bottom, 2: split

FRAME:BUF_n_BASE=_d_ ; Buffer _n_ base address for fetching

FRAME:BUF_n_FRAME=_d_ ; Buffer _n_ frame number

FRAME:BUF_n_WIDTH=_d_ ; Buffer _n_ width

FRAME:BUF_n_HEIGHT=_d_ ; Buffer _n_ height

FRAME:BUF_n_PIXELS=_d_ ; Buffer _n_ pixel progress

FRAME:BUF_n_LINES=_d_ ; Buffer _n_ line progress

FRAME:BUF_n_RAWBLOCKS=_d_ ; Buffer _n_ raw blocks per line

FRAME:BUF_n_RAWLINES=_d_ ; Buffer _n_ raw lines

FRAME:BUF_n_RAWOFFSET=_d_ ; Buffer _n_ raw offset

FRAME:BUF_n_TIMESTAMP=_x_ ; Buffer _n_ hexadecimal 64-bit time stamp

FRAME:BUF_n_RETIMESTAMP=_x_ ; Buffer _n_ trigger rising edge time stamp

FRAME:BUF_n_FETIMESTAMP=_x_ ; Buffer _n_ trigger falling edge time stamp

FRAME:BUF_n_REATIMESTAMP=_x_ ; Buffer _n_ trigger A rising edge time stamp

FRAME:BUF_n_FEATIMESTAMP=_x_ ; Buffer _n_ trigger A falling edge time stamp

FRAME:BUF_n_REBTIMESTAMP=_x_ ; Buffer _n_ trigger B rising edge time stamp

FRAME:BUF_n_FEBTIMESTAMP=_x_ ; Buffer _n_ trigger B falling edge time stamp

FRAME:END

### STATUS

The output from the native STATUS command is written to the async message port in the following format, minus the comments in grey:

STATUS:BEGIN

STATUS:VALID=_n_ ; _n_ = 1 if remaining status fields are valid

STATUS:COUNT=_n_ ; Number of times system status has been updated

STATUS:LOG=_n_ ; Number of log entries available

STATUS:POWER=_n_ ; Power status. Possible values:

; 0: Unknown – \_usually an internal error

; 1: Not Configured – \_no configuration applied

; 2: Off – \_power to the CCD is off

; 3: Intermediate – \_some modules have enabled

; power to the CCD, some have not

; 4: On – \_Power to the CCD is on

; 5: Standby – \_System is in standby

STATUS:POWERGOOD=_n_ ; _n_ = 1 when system power supply is good

STATUS:OVERHEAT=_n_ ; _n_ = 1 when system is overheating

STATUS:BACKPLANE_TEMP=_f_ ; Floating point backplane temperature in C

STATUS:P2V5_V=_f_ ; +2.5V system supply voltage in V

STATUS:P2V5_I=_f_ ; +2.5V system supply current in A

STATUS:P5V_V=_f_ ; +5V system supply voltage in V

STATUS:P5V_I=_f_ ; +5V system supply current in A

STATUS:P6V_V=_f_ ; +6V system supply voltage in V

STATUS:P6V_I=_f_ ; +6V system supply current in A

STATUS:N6V_V=_f_ ; -6V system supply voltage in V

STATUS:N6V_I=_f_ ; -6V system supply current in A

STATUS:P17V_V=_f_ ; +17V system supply voltage in V

STATUS:P17V_I=_f_ ; +17V system supply current in A

STATUS:N17V_V=_f_ ; -17V system supply voltage in V

STATUS:N17V_I=_f_ ; -17V system supply current in A

STATUS:P35V_V=_f_ ; +35V system supply voltage in V

STATUS:P35V_I=_f_ ; +35V system supply current in A

STATUS:N35V_V=_f_ ; -35V system supply voltage in V

STATUS:N35V_I=_f_ ; -35V system supply current in A

STATUS:P100V_V=_f_ ; +100V system supply voltage in V

STATUS:P100V_I=_f_ ; +100V system supply current in A

STATUS:N100V_V=_f_ ; -100V system supply voltage in V

STATUS:N100V_I=_f_ ; -100V system supply current in A

STATUS:USER_V=_f_ ; User system supply voltage in V

STATUS:USER_I=_f_ ; User system supply current in A

STATUS:HEATER_V=_f_ ; Heater system supply voltage in V

STATUS:HEATER_I=_f_ ; Heater system supply current in A

STATUS:FANTACH=_n_ ; Fan speed in RPM (Rev F only)

STATUS:MOD_m_/TEMP=_f_ ; Floating point module _m_ temperature in C

STATUS:MOD_m_/LVLC_V_n_\=_f_ ; LV(X)Bias only: Floating point module _m_ low

; voltage low current n voltage reading in V

; _n_ = 1 to 24 maps to LV1 to LV24

STATUS:MOD_m_/LVLC_I_n_\=_f_ ; LV(X)Bias only: Floating point module _m_ low

; voltage low current n current reading in mA

; _n_ = 1 to 24 maps to LV1 to LV24

STATUS:MOD_m_/LVHC_V_n_\=_f_ ; LV(X)Bias only: Floating point module _m_ low

; voltage high current _n_ voltage reading in V

; _n_ = 1 to 6 maps to LV25 to LV30

STATUS:MOD_m_/LVHC_I_n_\=_f_ ; LV(X)Bias only: Floating point module _m_ low

; voltage high current _n_ current reading in mA

; _n_ = 1 to 6 maps to LV25 to LV30

STATUS:MOD_m_/HVLC_V_n_\=f ; HV(X)Bias only: Floating point module _m_ high

; voltage low current _n_ voltage reading in V

; _n_ = 1 to 24 maps to HV1 to HV24

STATUS:MOD_m_/HVLC_I_n_\=_f_ ; HV(X)Bias only: Floating point module _m_ high

; voltage low current _n_ current reading in mA

; _n_ = 1 to 24 maps to HV1 to HV24

STATUS:MOD_m_/HVHC_V_n_\=_f_ ; HV(X)Bias only: Floating point module _m_ high

; voltage high current _n_ voltage reading in V

; _n_ = 1 to 6 maps to HV25 to HV30

STATUS:MOD_m_/HVHC_I_n_\=_f_ ; HV(X)Bias only: Floating point module _m_ high

; voltage high current _n_ current reading in mA

; _n_ = 1 to 6 maps to HV25 to HV30

STATUS:MOD_m_/TEMPA=_f_ ; Heater(X) only: Floating point temperature

; sensor A reading in K

STATUS:MOD_m_/TEMPB=_f_ ; Heater(X) only: Floating point temperature

; sensor B reading in K

STATUS:MOD_m_/TEMPC=_f_ ; HeaterX only: Floating point temperature

; sensor C reading in K

STATUS:MOD_m_/HEATERAOUTPUT=_f_ ; Heater only: Floating point heater A

; output in V

STATUS:MOD_m_/HEATERBOUTPUT=_f_ ; Heater only: Floating point heater B

; output in V

STATUS:MOD_m_/HEATERAP=_d_ ; Heater only: Heater A P term contribution

; to PID loop (signed integer)

STATUS:MOD_m_/HEATERAI=_d_ ; Heater only: Heater A I term contribution

; to PID loop (signed integer)

STATUS:MOD_m_/HEATERAD=_d_ ; Heater only: Heater A D term contribution

; to PID loop (signed integer)

STATUS:MOD_m_/HEATERBP=_d_ ; Heater only: Heater B P term contribution

; to PID loop (signed integer)

STATUS:MOD_m_/HEATERBI=_d_ ; Heater only: Heater B I term contribution

; to PID loop (signed integer)

STATUS:MOD_m_/HEATERBD=_d_ ; Heater only: Heater B D term contribution

; to PID loop (signed integer)

STATUS:MOD_m_/DINPUTS=_bbbbbbbb_; LV(X)Bias and Heater(X): reports the status

; of DIO1 to DIO8 (each is 0=low or 1=high)

STATUS:MOD_m_/MAG_V_n_\=_f_ ; HS only: Floating point module _m_ magnitude _n_

; voltage reading in V

STATUS:MOD_m_/MAG_I_n_\=_f_ ; HS only: Floating point module _m_ magnitude _n_

; current reading in mA

STATUS:MOD_m_/OFS_V_n_\=_f_ ; HS only: Floating point module m offset _n_

; voltage reading in V

STATUS:MOD_m_/OFS_I_n_\=_f_ ; HS only: Floating point module _m_ offset _n_

; current reading in mA

STATUS:MOD_m_/DINPUTS=_bbbb_ ; HS and LVDS: reports the status of

; DIO1 to DIO4 (each is 0=low or 1=high)

STATUS:MOD_m_/VCPU_OUTREG_n_\=_d_ ; Modules with DIO: VCPU output register n

; (unsigned 16-bit integer)

STATUS:END

### SYSTEM

The output from the native SYSTEM command is written to the async message port in the following format, minus the comments in grey:

SYSTEM:BEGIN

SYSTEM:BACKPLANE_TYPE=_n_ ; _n_ = 1 for an X4 backplane, _n_ = 2 for X12

SYSTEM:BACKPLANE_REV=_n_ ; Backplane PCB revision, 0 = A, 1 = B…

SYSTEM:BACKPLANE_VERSION=_n_._n_._n_ ; Backplane firmware, major.minor.build

SYSTEM:BACKPLANE_ID=_x_ ; 16 hexadecimal digit backplane unique ID

SYSTEM:MOD_PRESENT=_x_ ; Hexadecimal bit field: a 1 in the LSB

; indicates a module is present in slot 1

SYSTEM:MOD_m_\_TYPE=_n_ ; Reports module type for slots 1…_n_.

; 0: None

; 1: Driver

; 2: AD

; 3: LVBias

; 4: HVBias

; 5: Heater

; 7: HS

; 8: HVXBias

; 9: LVXBias

; 10: LVDS

; 11: HeaterX

; 12: XVBias

; 13: ADF

; 14: ADX

; 15: ADLN

; 16+: Unknown

SYSTEM:MOD_m_\_REV=_n_ ; Module _m_ PCB revision, 0 = A, 1 = B…

SYSTEM:MOD_m_\_VERSION=_n_._n_._n_ ; Module _m_ firmware, major.minor.build

SYSTEM:MOD_m_\_ID=_x_ ; 16 hexadecimal digit module _m_ unique ID

SYSTEM:END

## ARC (AstroCam)

The ARC detector controller firmware utilizes "3-letter" commands that can have up to four 24-bit arguments. The ARC-22 Timing Board will in most cases reply to these commands with an ASCII 'DON' (0x444F4E) on success or an ASCII 'ERR' (0x455454) on error, although some commands can produce other errors or return values. Table 4 shows return values which are mapped to their ASCII string counterparts so that when the camera server encounters one of these return values, the associated string will instead be returned; all other return values are returned by decimal (base 10) value.

Table 4. ASCII string return values for specified ARC return codes.

| ARC return value | string returned |
| --- | --- |
| 0x00455252 | ERR |
| 0x00444F4E | DON |
| 0x544F5554 | TOUT |
| 0x524F5554 | ROUT |
| 0x48455252 | HERR |
| 0x00535952 | SYR |
| 0x00525354 | RST |
| 0x00434E52 | CNR |

The 3-letter commands that are accepted by the controller are wholly dependent on the firmware that is loaded into the timing board and therefore any combination of 3-letter commands could exist; therefore this section can neither completely nor accurately describe all of the native 3-letter commands for your particular firmware. There are however, some commonly used, almost "standard" commands which are typically flashed into all ARC-22 timing board EEPROMs; these will be described here.

### POF – Power Off

usage: POF

Turn off the biases and clocks.

### PON – Power On

usage: PON

Turn on the biases and clocks.

### RDM – Read Memory

usage: RDM <_addr_\> <_val_\>

Read from memory address <_addr_\>. This is flashed into the on-board EEPROM so it is available even without uploading firmware.

### SBN – Set Bias Number

usage: SBN <_boardid_\> <_dac#_\> <_BOARD_\> <_adu_\>

Sets the output DAC number <_dac#_\> on board ID <_boardid_\> to the voltage specified by <_adu_\>.  

The ID number of the board <_boardid_\> is {0:15}.  

<_dac#_\> is the DAC number {0:7}.  

<_BOARD_\> is the string name of the board, "CLK" or "VID" and can be substituted with the hex value of those strings, 0x434C4B or 0x564944, respectively.

<_adu_\> represents the voltage in A/D units, {0:4095} scaled to the max output voltage. _E.g._ for a 3.3V system, <_adu_\> = 4095 x voltage / 3.3.

### SMX –  Set Multiplexer

usage: SMX <_boardid_\> <_mux1_\> <_mux2_\>

The clock driver board has two multiplexed outputs. This specifies the MUX values to be output to the clock driver board. <_boardid_\> is the board ID of the clock driver {0:15} and <_mux1_\> and <_mux2_\> are the clocks outputs {0:23}.

### TDL –  Test Data Link

usage: TDL <_number_\>

Test fiber optic data link.

Writes a number to the timing board which returns the same number; used to test the operability of the fiber optic data link between the host and the timing board. This is flashed into the on-board EEPROM so it is available even without uploading firmware.

### WRM – Write Memory

usage: WRM <_addr_\> <_val_\>

Write <_val_\> to address <_addr_\>. Note that the Y:memory starts at address 0x400000. This is flashed into the on-board EEPROM so it is available even without uploading firmware.
