Firmware Components


Overview


This directory documents the firmware components and their origins required for UN1CA XV.


The initial target is the Samsung Galaxy A52s 5G (SM-A528B, a52sxq).


Firmware Sources


Samsung Galaxy S23+


The initial One UI 8.5 system base is planned to use the following firmware components:




system


product


system_ext




These components are intended to provide the Samsung One UI userspace environment.


Samsung Galaxy A52s 5G


The following device-specific components are planned to remain based on the original A52s platform:




vendor


odm


Device-specific kernel.


Hardware-dependent firmware and configuration.




Compatibility Requirements


Every component must be checked for:




Android version compatibility.


Framework and vendor interface compatibility.


Hardware dependencies.


Kernel compatibility.


SELinux policy compatibility.


Required proprietary libraries and services.




Component Integrity


For development and release management:




Record the original firmware source and build identifier.


Maintain SHA-256 checksums for tracked artifacts.


Preserve applicable copyright and license notices.


Document modifications to imported components.


Keep proprietary components separate from redistributable project code.




Distribution Policy


UN1CA XV does not claim ownership of Samsung proprietary firmware or binaries.


Firmware redistribution must respect the applicable rights and licensing conditions.


Development Status


Firmware integration has not started.


The exact firmware builds and component compatibility will be documented after inspection and validation.


