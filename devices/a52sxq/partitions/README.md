A52sxq Partition Layout


Overview


This document describes the partition-layout research required for UN1CA XV on the Samsung Galaxy A52s 5G (SM-A528B, a52sxq).


The original device partition layout must be preserved and treated as the reference for all device-specific integration work.


Partition Categories


The following partition groups require identification and validation:


Boot and Recovery




Boot


Recovery


Vendor Boot, if applicable


Device-specific boot configuration




Android System




System


System_ext


Product


Vendor


ODM




Verified Boot and Security




VBMeta


Device-specific verified boot metadata


Related boot integrity configuration




Firmware and Hardware




Modem


Bluetooth firmware


DSP firmware


Other hardware-specific firmware partitions




Partition Research Requirements


Before implementation, the development team must verify:




Actual partition names.


Partition sizes and filesystem types.


A/B or A-only update configuration.


Dynamic partition configuration.


Logical partition metadata.


Verified Boot requirements.


Device-specific recovery and flashing behavior.




Integration Principles




Preserve the original A52s partition architecture.


Do not assume S23+ partition layouts are compatible.


Do not modify partition metadata based on unverified assumptions.


Validate image formats and compatibility before integration.


Keep device-specific firmware components separate from system firmware.




Development Status


The partition layout has not yet been fully documented or validated.


This document is a research checklist, not a flashing guide.


