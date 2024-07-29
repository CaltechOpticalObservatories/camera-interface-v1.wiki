## PROTOCOL
The user interface to the detector controller server supports standard TCP/IP sockets. The
interface uses simple mnemonic, English-looking ASCII-character commands and return
values.

## CONFIGURATION
User-configurable parameters are defined in a configuration file which is read upon start-up
of the server. When the server is run as a daemon then the configuration file will also be
read when the HUP signal is received. The configuration file is ASCII plain text formatted as:
```c
KEY=VALUE # optional comment
```
Configuration keys also support arrays by specifying the configuration line as:
```c
KEY=(IDX VALUE)
KEY=(IDX VALUE)
etc.
```
This will assign `VALUE` to index `IDX` in an array of keys of name `KEY`. Allowed keywords are
shown in Table 1. Any text following the number sign "#" is ignored and may be used to
include comments. Some of these keys can only be set in the configuration file and cannot
be changed while the server is running, but others are simply defaults which can be readily
changed or overridden by a command. Keys which can be changed or overridden via
command are indicated in the 3rd column of Table 1 by the command which changes them.

*Table 1. Server configuration keywords*
| KEY | Description | Command override? |
|-|-|-|
| ARCHON_IP | IP address for Archon controller communications `Archon only` | no |
| ARCHON_PORT | Port number for Archon controller communications `Archon only` | no |
| EXPOSE_PARAM | Archon parameter used to trigger an exposure (param=1 to trigger exposure) `Archon only` | no |
| SHUTENABLE_PARAM | Archon parameter used to enable/disable shutter opening on exposure (see SHUTENABLE_ENABLE and SHUTENABLE_DISABLE) `Archon only` | no |
| SHUTENABLE_ENABLE | `optional` Value to write parameter identified by SHUTENABLE_PARAM which enables shutter opening on exposure. Default value is 1 if omitted. `Archon only` | no |
| SHUTENABLE_DISABLE | `optional` Value to write parameter identified by SHUTENABLE_PARAM which **disables** shutter opening on exposure. Default value is 0 if omitted. `Archon only` | no |
| HDR_SHIFT | Sets the number of bits to right-shift the Archon buffer when in HDR mode, i.e. SAMPLEMODE=1, 32 bits per pixel. `Archon only` | hdrshift |
| TRIGIN_EXPOSE_PARAM | Parameter name used to control normal, timed exposures triggered externally by TRIGIN. See External Triggering §8.1. `Archon only` | no |
| TRIGIN_EXPOSE_ENABLE | `optional` Value to write to parameter identified by TRIGIN_EXPOSE_PARAM to enable externally triggered timed exposures. Default value is 1 if omitted. `Archon only` | no |
| ARCHON_IP | IP address for Archon controller communications `Archon only` | no |
| ARCHON_IP | IP address for Archon controller communications `Archon only` | no |
| ARCHON_IP | IP address for Archon controller communications `Archon only` | no |








