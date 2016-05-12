### SourceSim 
SourceSim is a program to simulate electrons and gammas from a radioactive source (e.g. SR-90, Am-241) interacting with pixel sensors. Shielding and triggering can be simulated and the setup (e.g. geometry, materials) can be easily changed. 
The current version does support only a very simple simple digitization!

The program is described in the following. GEANT4 related informations are given in brackets. 
To understand how a GEANT4 simulation works and howto install GEANT4 please use the sources given [here](http://geant4.cern.ch/support/userdocuments.shtml).

### Installation
A GEANT4 installation is needed and it is recommend to use a Linux/Unix system since multi-threading is not supported with Windows. If you do not know how to compile and start SourceSim you can check the [GEANT4 examples](http://geant4.cern.ch/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/ch10s02.html).

### Experimental setup
![](https://cloud.githubusercontent.com/assets/6951141/4902367/dbe56aec-6438-11e4-9d83-d08b42a14e3c.jpg)
The experimental setup (_G4VUserDetectorConstruction_) consist of the following objects:
  * **Experimental world:**
    The experimental world defines where the experiment takes place. The standard parameter describe a room filled with air (_G4_AIR_) with a size of x/y/z = 10/10/20 cm. One can interactively change the experimental world (_DetectorMessenger::G4UImessenger_). The commands are: 
    * _/setup/world/material variable_: Set the world material. Vaccum is called _Galactic_.
    * _/setup/world/xy variable unit_: Set the xy dimension.
    * _/setup/world/z variable unit_: Set the z dimension.

* **Particle source:**
The particle source creates the primary particles that interact with the sensor. The particle source is done by using the [Geant4 General Particle Source.](http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/ch02s07.html). Two scripts (beam.mac, Source.mac) setup the GPS, to create a 3.2 GeV/c electron beam or electrons from Sr-90. One can change these macros to change the particle source or 
interactively change the GPS (_e.g. /gps/energy 500 keV_).

* **Source Shield:**
  The source shield is placed between the source and the sensor. The standard parameter describe plate of stainless steel (_G4_STAINLESS-STEEL_) with x/y/z = 30/30/1 mm.
The interactive commands are: 
  * _/setup/sourceshield/enable variable_: Disables the source shield if variable = 0.
  * _/setup/sourceshield/material variable unit_: Set the material.
  * _/setup/sourceshield/xy variable unit_: Set the x, y dimension.
  * _/setup/sourceshield/thickness variable unit_: Set the z dimension.
  * _/setup/sourceshield/pos variable unit_: Set the position as a x y z vector (e.g. 2 3 4 cm).

* **Collimator:**
  The source collimator is placed between the source and the sensor and consists of two cylinders. The standard parameters describe a collimator consisting of a brass cylinder (r = 1 .. 2.5 cm) filled with a plexiglass cylinder (r = 0.005 .. 1 cm).
The interactive commands are:
  * _/setup/collimator/enable variable_: Disables the collimator if variable = 0.
  * _/setup/sourceshield/materialinner variable unit_: Set the material of the inner cylinder.
  * _/setup/sourceshield/materialouter variable unit_: Set the material of the outer cylinder.
  * _/setup/sourceshield/radiusinner variable unit_: Set the innermost radius.
  * _/setup/sourceshield/radiusmiddle variable unit_: Set the radius in the middle. That is the outer radius of the inner cylinder and the inner radius of the outer cylinder.
  * _/setup/sourceshield/radiusouter variable unit_: Set the radiusouter radius.
  * _/setup/sourceshield/thickness variable unit_: Set the thickness.
  * _/setup/sourceshield/pos variable unit_: Set the position as a x y z vector (e.g. 2 3 4 cm).

* **Sensor:**
  The sensor is like the source shield but cannot be deactivated. The commands start with _/setup/sensor/_. Rotation is also possible with _/setup/sensor/rot variable_. Standard parameter create a 2x2 cm silicon sensore of 200 um thickness.

* **Trigger:**
  See source shield. The commands start with _/setup/trigger/_.

* **Shield:**
  See source shield. The commands start with _/setup/shield/_. The standard material is lead.

### Data
During a simulation different histograms are filled with data. These histograms are:

  0. Primary Energy Distribution (index 0)
  1. Primary x Distribution (index 1)
  2. Primary y Distribution
  3. Secondary electrons energy distribution (e.g. ion decay)
  4. Secondary photons energy distribution
  5. Shield particle energy distribution (before)
  6. Shield particle energy distribution (after)
  7. Sensor energy deposit
  8. Sensor track length
  9. Sensor track In angle
  10. Sensor track Out angle
  11. Sensor energy deposit (triggered)
  12. Sensor dE/dx

One can change the range and number of bins with commands like:
_/analysis/h1/set 0 500 0 5 GeV_. This example changes the histogram with index 0 (energy distribution of primary particle) to have 500 bins from 0 to 5 GeV.

### Run

* **Macro mode**
You can just run a macro defining your setup with
```
./SourceSim -m macro -t 8
```
Where _macro_ is the macro name and the option -t 8 sets the number of parallel threads to safe time.

* **Interactive interface mode**

  * Start SourceSim
  ```
  ./SourceSim
  ```
  * Setup the interface by typing into the command line of SourceSim (Session prompt)
  ```
  /control/execute vis.mac
  /control/execute gui.mac
  ```
  * Now you can change the physic used and change the setup according to your needs
  * Press _Run->Init_
  * Now you can start a run with: Run->1e4 events or start a script.

