# Proposed Solution
* Combine data into as large a chunk as reasonable in ERDDAP
  * Improves efficiency of automated and manual access to data
* Use queries to subset erddap amalgamations as needed
  * Subset is dynamic and can be done on any of the fields in the data.
  * Subset query can be used when linking to erddap from ckan
* Create CKAN records for logical groups such as per site, transect, geographic area, etc. 
* Link CKAN record to ERDDAP amalgamation or a subset thereof as appropriate.
  * If needed multiple ERDDAP datasets can be linked to one ckan record but usability is improved if users do not need to click on multiple links to download data
  * If multiple xml metadata files are needed, to provide metadata on multiple deployments for example, then these can be listed in the CKAN record by making the xml_location_url field a list of file locations. This must be done via the api as the spatial harvester does not handle this edge case currently.
> From Solutions Architecture meeting notes, 20 May 2020