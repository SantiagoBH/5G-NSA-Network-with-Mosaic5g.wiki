## Description
A radio access network (RAN) is a part of a mobile telecommunications system that connects user equipment (UE) to the core network through wireless connections. It is responsible for managing the radio communication between the UE and the core network, which includes handling the control and data signals for voice, video, and data transmission. The RAN consists of a set of base stations or cell sites, each of which covers a specific geographical area, called a cell. The base stations communicate with the UE using radio frequency signals and are responsible for managing the radio resources, such as assigning frequencies and transmission power, scheduling transmissions, and handling handovers between cells.

## Install RAN
Use the `build_m5g` script to install the OAI RAN snaps:

```python
cd mosaic5g/
./build_m5g -R
```
```python
sudo snap connect oai-ran:log-observe
sudo snap connect oai-ran:network-control
sudo snap connect oai-ran:netlink-connector
sudo snap connect oai-ran:process-control
sudo snap connect oai-ran:cpu-control
sudo snap connect oai-ran:raw-usb
