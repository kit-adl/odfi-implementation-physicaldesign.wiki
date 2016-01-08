Welcome to the Physical Design Repository
This module contains mostly TCL scripts used to write tools for ASIC physical design

## Module Setup

To use the TCL packages provided by this module, you just need to make the  _tcl/pkgIndex.tcl_ file available.

### Using the [ODFI Package Manager](https://github.com/richnou/odfi-manager)

First, clone/setup the odfi manager using  [this manual](https://github.com/richnou/odfi-manager/wiki)

Then, install the module, it is part of the default ODFI configuration

    odfi --install local.implementation-physicaldesign

Make sure you have isntalled the [dev-tcl](https://github.com/unihd-cag/odfi-dev-tcl), it is used by all the functionalities:

    odfi --install local.implementation-physicaldesign

### Manually 

- Source the tcl/pkgIndex.tcl in your TCL application
- Add the path to the tcl/ folder to the TCLLIBPATH environment variable

### Dependencies

Some Other Modules are required by this module, depending on which functionality you are using. 
Check Documentation for requirements

## Flow API

### Dependencies

This API requires the [dev-tcl](https://github.com/unihd-cag/odfi-dev-tcl) TCL toolset.
If you are using the ODFI manager, install/update it:

    odfi --install local.dev-tcl

### Loading the module 
The Flow API is used to create wrapped TCL functions with support for global variable resolutions, and extra utilities to easily reload the code when experimenting in tools.

To use the Flow API, just load the package from your TCL interpreter, make sure the module has been made available before:

  package require odfi::implementation::flow 


## Cadence Vendor Additions

Most of the libraries need Itcl which is not in the default Tcl Interpreter provided in Cadence Tools. 

The ITCL module library is however provided by this module, and a proper package requirement script is set if you are using the module from the following tools:

- RTL Compiler (rc)
- Encounter (encounter)

## Generic Vendor Additions

If you are running inside a custom interpreter provided by another vendor, you load the provided ITCL module by using a special wrapper package:

     package require vendor::Itcl 3.4

