Welcome to the Physical Design Repository
This module contains mostly TCL scripts used to write tools for ASIC physical design

## Flow API

The Flow API is used to create wrapped TCL functions with support for global variable resolutions, and extra utilities to easily reload the code when experimenting in tools.

## Cadence Vendor Additions

Most of the libraries need Itcl which is not in the default Tcl Interpreter provided in Cadence Tools. 
The ITCL module library is however provided by this module
