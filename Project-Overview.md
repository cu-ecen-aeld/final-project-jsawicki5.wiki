
# Overview
As a highlevel overview, this project will get a GPS Fix and report it over MQTT at fixed intervals. For the purposes of this course and due to limitations of the hardware on hand,the project will utilize an Ethernet connection to report the GPS Data to the MQTT Broker (Eventually a WiFi connection or a cell modem could be used). The device will subscribe to an MQTT topic that can update the GPS report interval.

```mermaid
graph TD;
    A[MQTT Broker] --> B[Internet Gateway];
    B --> C[Ethernet];
    C --> D[Host];
    D --> E[UBlox SARA-R520 Modem];
    F --> B[Remote SSH Connection];
```


# Target Build System
Buildroot will be used for this project

# Hardware Platform
## Microchip SAMA5D27-SOM1-EK1
This eval kit will be used as the host. 
- [Hardware Information](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mcu-dev-boards/32-bit-kits/atsama5d27-som1-ek1/)
- [Buildroot Information](https://www.linux4sam.org/bin/view/Linux4SAM/BuildRoot)
## u-Blox SARA-R520M8S
This modem will be used for GPS data
- [Hardware Information](https://www.u-blox.com/en/product/sara-r5-series)

# Open Source Projects Used
- Eclipse Mosquitto Client C Library

# Previously Discussed Content
The Project will use portions of aesdsocket and aesdchar.

# New Content
- MQTT protocol
- sending/recieving serial data to external hardware
- parsing of AT commands

# Shared Material
I plan to utilize a version of an AT command statemachine I have developed for work.

# Source Code Organization
Buildroot or Yocto Repository will be hosted at [My Repo](https://github.com/cu-ecen-aeld/final-project-jsawicki5.git)

ApplicationX code will be hosted in in a repository at [My App Repo](https://github.com/jsawicki5/final-project-app.git)

## Team project members:
- Project Owner: Myself
- Development Team: Myself
- Scrum Master: Dan

# Schedule Page
TBD: Include link to shared schedule wiki page below.