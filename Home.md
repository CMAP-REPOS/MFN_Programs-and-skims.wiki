Welcome to the MFN_Programs-and-skims wiki!

This repository includes procedures to maintain and update CMAP's Master Freight Network (MFN) and Freight Skims. 

***
**Conceptual Background**

CMAP's Master Freight Network (MFN) is primarily used to develop Freight Skim inputs that are used in CMAP's Freight Forecasting Model. 

_Master Freight Network (MFN)_

The MFN is composed of different node and link networks. For the highway and rail portion of the network, additional network detail is provided for the CMAP region.
* Highway
* Rail
* Inland Waterway 
* Crude Oil 
* Coal NEC
* Petroleum 

The MFN also contains several logistics nodes which represent key terminal locations in the region. There are two notable Logistics nodes in the MFN
* 140: Crete Rail Terminal, this rail terminal is only active in certain model run scenarios (see below)
* 143: South Suburban Airport, this airport is only active 2035 and after

_Freight Skims_

The Freight Skims currently support two different model run scenarios:
* 100: logistics node 140 not active any years 
* 200: logistics node 140 active all years

The Freight Skims are executed with different scenarios in EMME, where # reflects the model run scenario (100, 200):
* #00: Base Freight Network
* #01: Skim Network for Trucks
* #02: Skim Network for Inland Waterways
* #10: Crude Oil Pipeline Network
* #11: Petroleum Pipeline Network
* #12: Coal NEC Pipeline Network


***

The general workflow is as follows:

**MFN Maintenance and Batchin File Generation**
1. Generate highway portion of the MFN from recent MHN
2. Assemble complete MFN geodatabase 
     * Highway links and nodes
     * Rail links, nodes, and itineraries
     * Pipeline network links and nodes
     * Waterway network links and nodes
3. Apply any manual updates to the network geodatabase as needed
4. Generate EMME batchin files from the MFN
5. **Generate additional freight skimming inputs from the TBM**
6. **Run freight skims**

