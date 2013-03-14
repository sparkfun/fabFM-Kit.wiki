In order to figure out which firmware and enclosure match your hardware, first locate the hardware version number on the back side of the PCB. The version number location on the PCB can change, but it should always be somewhere on the back side of the PCB.

[![version location](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/version.jpg)](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/version_large.jpg)

After you know your hardware version number, you can click on the links in the _Hardware Version_ column to get the most up-to-date and stable design files for your specific hardware version. If you want to look at previous versions of anything, check out the full [commit history](https://github.com/sparkfun/fabFM-Kit/commits/master).  

The current combination of firmware, hardware, and enclosure versions being shipped are indicated by a star (*) in the left most column. There very well could be new firmware from what is on your board. You can upload new firmware by downloading the most recent Arduino sketch from the links below, then follow this [guide](https://github.com/sparkfun/fabFM-Kit/wiki/Modifications) to upload new firmware.

|Shipping|Link to Repo|Hardware Version|Supported Firmware|Supported Enclosure |Modifications|
|---|------------|-----------------|--------------------|--------------------|---------------|
| * |[v10.10.10](https://github.com/sparkfun/fabFM-Kit/tree/v10.10.10)|v10|v10|v10|              
|   |[v10.11.10](https://github.com/sparkfun/fabFM-Kit/tree/v10.11.10)|v10|v11|v10|v11 firmware: one click per station change, each click represents 0.2MHz change|