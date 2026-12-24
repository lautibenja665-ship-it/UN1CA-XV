Building UN1CA XV


This document describes the planned development environment and build requirements for UN1CA XV.


Build instructions are currently a work in progress. The exact build process will be documented and updated as development progresses.


1. Project Target




Component
Target




Device
Samsung Galaxy A52s 5G


Device codename
a52sxq


Device platform
Qualcomm Snapdragon 778G


Initial firmware base
Samsung Galaxy S23+


Initial One UI target
One UI 8.5


Kernel
Device-specific A52s kernel


Vendor
Original A52s device vendor


ODM
Original A52s device ODM




2. Development Environment


The recommended development environment will be a modern 64-bit Linux distribution.


Ubuntu LTS is the planned primary development environment.


Other Linux distributions may work, but they are not officially documented yet.


3. Required Tools and Dependencies


The development environment is expected to require:


General Development Tools




Git


Python 3


Java Development Kit


CMake


Ninja


Make


GCC and G++


Clang and LLVM




Android Development Tools




Android SDK Platform Tools


Android Build Tools


Android Image Kitchen or equivalent utilities


Android platform image utilities


AVB tools


EROFS utilities


Sparse image utilities


Payload extraction tools




Additional Utilities




Git Repo


Device-specific firmware extraction tools


Archive utilities


Checksum utilities




Exact versions and installation commands will be documented after the build environment is validated.


4. Required Sources and Components


The initial development process is expected to use the following components:


Samsung Firmware




Galaxy S23+ firmware as the initial One UI 8.5 system base.


Galaxy A52s firmware components required for device compatibility.




Device-Specific Components




Galaxy A52s vendor.


Galaxy A52s ODM.


Device-specific kernel sources and configuration.


Device-specific hardware configuration files.




Project Sources




UN1CA project foundations.


UN1CA XV-specific scripts and modifications.


Additional third-party components when required.




All third-party components must retain their respective licensing and attribution notices.


5. Build Process


The exact build pipeline is not finalized yet.


The planned development stages are:




Prepare and validate the Linux development environment.


Obtain the required source code and firmware components.


Inspect and extract the required firmware partitions.


Prepare the device-specific configuration.


Integrate the One UI system components.


Apply UN1CA XV modifications.


Build and package the ROM.


Verify package integrity and update metadata.


Perform device compatibility and stability testing.




6. Testing


Every development build should be tested before being considered suitable for wider distribution.


Testing should cover:




Boot and initialization.


Display and touchscreen.


Cellular connectivity and dual SIM.


Wi-Fi and Bluetooth.


Cameras.


Audio and microphones.


Fingerprint sensor.


Sensors.


Charging and battery reporting.


Thermal behavior.


Memory management.


System stability.




7. Build Status


UN1CA XV is currently in the initial project preparation stage.


No official or publicly tested ROM build is available yet.


Build instructions will be updated as the development process becomes reproducible.


8. Important Notes




Do not redistribute proprietary Samsung firmware or binaries without appropriate authorization.


Preserve all third-party license notices.


Never assume that components from another Samsung device are automatically compatible.


Always keep device-specific compatibility and hardware validation as priorities.





UN1CA XV Development Team


