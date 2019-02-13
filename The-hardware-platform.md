# The hardware platform

## Here is what FORTI-2 is built on:

**Block diagram:**
 [ X ]

* BlackIce (see mystorm.uk) is the FPGA board used.
* SweetTea is a working name for the interface board connecting BlackIce to the TI-99/4A.
* IceTea is the working name for the whole project
* The Digilent I2S PMOD contains the stereo DAC and audio out jack.

Since the Digilent $13 PMODI2S was discontinued in favor of their $28 PMODI2S2 with sound in (not needed!) I consider making my own PMOD to carry a CS3443 stero DAC as well as MIDI connectors. Or this could be on the SweetTea board, but would require a connecting cable to the PMOD port.

Some imagined hardware configurations include using the system with TiPi and moving it from a sidecar into a P-Box slot.

[ X ] 
