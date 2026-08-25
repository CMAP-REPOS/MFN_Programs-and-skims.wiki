Welcome to the MFN_Programs-and-skims wiki!

This repository includes procedures to maintain and update CMAP's Master Freight Network (MFN) and Freight Skims. 

The general workflow is as follows:

**MFN Maintenance and Batchin File Creation**
1. Generate highway portion of the MFN from recent MHN
2. Assemble complete MFN geodatabase 
     * Highway links and nodes
     * Rail links, nodes, and itineraries
     * Pipeline network links and nodes
     * Waterway network links and nodes
3. Apply any manual updates to the network geodatabase as needed
4. Generate EMME batchin files from the MFN

**Freight Skims**

5. Generate additional freight skimming inputs from the TBM
6. Run freight skims