## COMMAND FORMAT
In general, commands which require a parameter and value set that parameter to that value.
Stating the parameter only, without the value, initiates a query to return the current value,
while inclusion of a value implies setting the named parameter to the specified value. Thus,
with one exception the "set" and "get" operations are inherent and not sent as separate
commands. For example, rather than sending commands like:

`set exptime 100` and `get exptime`

one would *instead* send only:

`exptime 100` and `exptime`

where the former sets the exposure time to 100 and the latter queries the current exposure
time. The exception to this design rule is the getp and setp commands used to get and set Archon parameters, respectively. These commands are used to avoid possible confusion between server commands and what might be an allowable Archon parameter name.

Any command received that is not among this syntax is assumed to be a native controller command and passed directly to the controller. This allows a user to interact directly with the controller. Every effort has been made to avoid mirroring native and server commands, but in the event that is unavoidable then sending the command in upper case should indicate that it is to be a controller-native command. In general, commands are sent as lower case, even native controller commands.