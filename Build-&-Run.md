## Software Configuration Management (SCM)
***
### Please refer to the User Manual (UM) and LMMD [Software Configuration Management (SCM)](https://qatrack.epa.gov/media/sop_tab/1399/G-LMMD-SOP-1399-0_SCM_signed.pdf) SOP for more information.
***
### ORD QA TRACK
SCM and version control are maintained in two SCM tools for ORD. GitHub is the primary repository for EPA developed source code and is the recommended repository for managing all code. [ORD QA TRACK](https://qatrack.epa.gov/) is another for the database file storage.
***
## Software Version Deployment
***
## Preferred Method Version Deployment
This section describes a step-by-step installation of the latest version update from GitHub to the user's computer.
***
## Current output formats
The core `stewi` module produces the following output formats:
[Flow-By-Facility](./format%20specs/FlowByFacility.md): Each row represents the total amount of release or waste of a single type in a given year from the given facility.
[Facility](./format%20specs/Facility.md): Each row represents a unique facility in a given inventory and given year
[Flow](./format%20specs/Flow.md):  Each row represents a unique flow (substance or waste) in a given inventory and given year
The `chemicalmatcher` module produces:
[Chemical Matches](./format%20specs/ChemicalMatches.md): Each row provides a common identifier for an inventory flow chemical
The `facilitymatcher` module produces:
[Facility Matches](./format%20specs/FacilityMatches.md): Each row provides a common identifier for an inventory facility
The `stewicombo` module produces:
[Flow-By-Facility Combined](./format%20specs/FlowByFacilityCombined.md): Analagous to the flowbyfacility, with chemical and facilitymatches added.

## Use of the repository output
The standard format files without any filtering are available in the module output directories in csv format (can be opened in Excel).
 These can be downloaded and used without knowledge of Python. Within github, to get all files, select 'Clone or download', and you can download all files in the repository as a .zip.
To download an individual file, browse and click on the .csv file of interest, then click download. 
If the file is displayed in your browser you can use your browser's > File > Save as 
commands to save it, but make sure you use a .csv extension with no other extension added.

## Installation of python module
Use of Python permits further customization the output.
This repository contains four libraries: `stewi`,`chemicalmatcher`,`facilitymatcher` and `stewicombo`. If you have Python 3.x installed, 
pip can be called to install the downloaded package. 

If you've downloaded and unzipped the file, open the command line and type
>pip install -e `directory_of_unzipped_folder`

where `directory_of_unzipped_folder` is a directory like `C:/Users/username/standardizedinventories`
This will install the three python libraries.

You can test the installation by opening up a Python console and entering
>> import stewi

>> import chemicalmatcher

>> import facilitymatcher

>> import stewicombo

If no error code is returned, the libraries are installed.