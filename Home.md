***
![StEWI](https://www.epa.gov/sites/production/files/2013-06/epa_seal_verysmall_trim.gif)
***
## Welcome to the Standardized Emission and Waste Inventories (StEWI) wiki!
## Standardized Emission and Waste Inventories (StEWI)
Provides processed EPA emission and waste generation inventories in standard tabular formats. The standard outputs may be further aggregated or filtered based on given criteria, and can be combined based on common facility and flows across the inventories. 

StEWI consists of a core module, `stewi`, that digests and provides the USEPA inventory data in standard formats. Two matcher modules, the `facilitymatcher` and `chemicalmatcher`, provide commons IDs for facilities and flows across inventories, which is used by the `stewicombo` module to combine the data, and optionally remove overlaps and remove double counting of groups of chemicals based on user preferences.

## USEPA Inventories Covered By Data Reporting Year (current version)
|Source|2011|2012|2013|2014|2015|2016|
|--|--|--|--|--|--|--|
|[Toxic Release Inventory](https://www.epa.gov/toxics-release-inventory-tri-program)|x|x|x|x|x|x|
|[RCRA Biennial Report](https://www.epa.gov/hwgenerators/biennial-hazardous-waste-report)|x||x||x||
|[National Emissions Inventory](https://www.epa.gov/air-emissions-inventories/national-emissions-inventory-nei)*|x|||x||x|
|[Emissions & Generation Resource Integrated Database](https://www.epa.gov/energy/emissions-generation-resource-integrated-database-egrid)||||x||x|

_*Only point sources included at this time from NEI_
