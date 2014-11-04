### SourceSim 
SourceSim is a program to simulate electrons and gammas from a radioactive source (e.g. SR-90, Am-241) interacting with pixel sensors. Shielding and triggering can be simulated and the setup (e.g. geometry, materials) can be easily changed. 
The current version does not support digitization of the interactions within the sensor yet!

The program is described in the following. GEANT4 related informations are given in brackets. 
To understand how a GEANT4 simulation works please use the sources given [here](http://geant4.cern.ch/support/userdocuments.shtml).

### Setup
The simulated setup (_G4VUserDetectorConstruction_) consist of the following objects:
  * Experimental hall:
    The experimental world defines where the experiment takes place. The standard parameter describe a room filled with air (_G4_AIR_) with a size of x/y/z = 10/10/20 cm. One can interactively change the experimental world (_DetectorMessenger::G4UImessenger_). The commands are: 
    * _/setup/world/material variable_: Set the world material. Vaccum is called _Galactic_.
    * _/setup/world/xy variable unit_: Set the xy dimension.
    * _/setup/world/z variable unit_: Set the z dimension.

* Particle source:
The particle source creates the primary particles that interact with the sensor. The particle source is done by using the [Geant4 General Particle Source.](http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/ch02s07.html). Two scripts (beam.mac, Source.mac) setup the GPS, to create a 3.2 GeV/c electron beam or electrons from Sr-90. One can change these macros to change the particle source or 
interactively change the GPS (_e.g. /gps/energy 500 keV_).

* Source Shield:
  The source shield is placed between the source and the sensor. The standard parameter describe plate of stainless steel (_G4_STAINLESS-STEEL_) with x/y/z = 30/30/1 mm.
The interactive commands are: 
  * _/setup/sourceshield/enable variable_: Disables the source shield if variable = 0.
  * _/setup/sourceshield/material variable unit_: Set the material.
  * _/setup/sourceshield/xy variable unit_: Set the x, y dimension.
  * _/setup/sourceshield/thickness variable unit_: Set the z dimension.
  * _/setup/sourceshield/pos variable unit_: Set the position as a x y z vector (e.g. 2 3 4 cm).

* Collimator

* Sensor

* Trigger

* Shield
