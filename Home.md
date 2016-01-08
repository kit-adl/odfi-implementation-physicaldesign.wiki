Welcome to the Physical Design Repository
This module contains mostly TCL scripts used to write tools for ASIC physical design

## Module Setup

To use the TCL packages provided by this module, you just need to make the tcl/pkgIndex.tcl available, either bei:

- Using the ODFI package manager [ODFI Package Manager](https://github.com/richnou/odfi-manager)
- Source the tcl/pkgIndex.tcl in your TCL application
- Add the path to the tcl/ folder to the TCLLIBPATH environment variable

## Flow API

The Flow API is used to create wrapped TCL functions with support for global variable resolutions, and extra utilities to easily reload the code when experimenting in tools.

To use the Flow API, just load the package from your TCL interpreter, make sure the module has been made available before:

  package require odfi::implementation::flow 


## Cadence Vendor Additions

Most of the libraries need Itcl which is not in the default Tcl Interpreter provided in Cadence Tools. 
The ITCL module library is however provided by this module