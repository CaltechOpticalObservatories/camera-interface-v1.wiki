## BACKGROUND
COO has developed a generic detector controller software suitable for operating both
STA/Archon and Astronomical Research Camera (a.k.a. "Leach") detector controllers.
Regardless of the type of detector (e.g. CCD, IR) a detector controller must perform the
same set of functions. These include configuring the controller hardware (load waveforms,
set biases, etc.), setting up for an exposure (set geometry, exposure time, etc.), initiating an
exposure, reading pixels and saving them in a FITS file. The detector controller software is a
server which provides this functionality to a client.

A variety of clients may connect to the server via standard sockets, send ASCII character
based commands to access all possible detector functions, and receive back ASCII
character replies.

This document describes the interface between a client and the detector controller server so
that any client can utilize it in any environment, whether that be in a lab/test/engineering
setting or as part of a suite of other software modules of a deployed instrument in a larger
observatory environment.

The intended audience for this document includes the following:
- detector engineers who wish to interface to a detector controller directly
- programmers who are integrating a detector controller into an instrument