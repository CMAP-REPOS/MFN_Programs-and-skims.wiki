Welcome to the MFN_Programs-and-skims wiki!

This repository includes procedures to maintain and update CMAP's Master Freight Network (MFN) and Freight Skims. 

***
**Conceptual Background**

CMAP's Master Freight Network (MFN) is primarily used to develop Freight Skims that are used in CMAP's Freight Forecasting Model. 

The MFN is composed of different national node and link networks. For the highway and rail portion of the network, additional network detail is provided for the CMAP region.
* Highway
* Rail
* Inland Waterway 
* Crude Oil 
* Coal NEC
* Petroleum 

All the network information is static across time except for the CMAP highway network. The CMAP highway network is updated biannually as a subset of CMAP's Master Highway Network (MHN). Because of this, future year freight skims predominantly reflect variation in the CMAP region highway network.
 
The Freight Skims currently support two different model run scenarios:
* 100: logistics node 140 not active any years 
* 200: logistics node 140 active all years


***

The general workflow is as follows:

**MFN Maintenance and Batchin File Generation**
1. Generate CMAP freight region highway link and nodes as a subset of a recent Master Highway Network geodatabase 
2. Assemble complete MFN geodatabase 
     * Highway links and nodes
     * Rail links, nodes, routes, and itineraries
     * Pipeline network links and nodes
     * Waterway network links and nodes
     * Mesozone polygons and centroids
3. Apply any manual updates to the network geodatabase as needed
4. Generate EMME batchin files from the MFN geodatabase
5. Generate additional freight skimming inputs from the TBM 
6. Run freight skims


***

**Freight Skim Output - used as inputs to CMAP's freight forecasting model**

**Geography Files:** 
* _cmap_data_zone_centroids.csv_: CMAP zone centroid coordinates
* _data_mesozone_centroids.csv_: Mesozone centroid coordinates
* _data_mesozone_gcd.csv_: Coordinates and great-circle distance of mesozone OD pairs 

**Year- and scenario-specific files:**
* _cmap_data_truck_EE_poe.csv_: Flag entrance and exit CMAP point-of-entry nodes for every mesozone OD pair external to the CMAP region
* _cmap_data_truck_IE_poe.csv_: Flag entrance or exit CMAP point-of-entry node for all OD pairs between an external mesozone and a CMAP mesozone
* _cmap_data_zone_employment.csv_: CMAP zonal employment
* _cmap_data_zone_skim.csv_: CMAP zonal OD peak and off-peak skimmed travel time and distance (miles)
* _data_mesozone_skims.csv_: Mesozone OD skimmed travel time
* _data_modepath_airports.csv_: Flag airport used to travel between mesozone OD pairs 
* _data_modepath_ports.csv_: Flag port used for bulk (B) and nonbulk (NB) good between mesozone OD pairs
* _data_modepath_miles.csv_: skimmed total network miles, domestic long-haul miles, domestic drayage miles, and international shipping miles for OD pairs by modepath. This file also contains flags for Truck and Rail point-of-entry passthrough of the CMAP region. 
* _data_modepath_skims.csv_: OD skim time and costs by modepath
