## Problem
The current method of aggregating metadata from the catalogues of Regional Associations (RAs) into the national catalogue assigns all datasets to an the RA as an organization.  The harvested records, in turn, point back to the source RA where the proper organization is mapped to the dataset.

Since all records point back to their source RA attribution isn't lost and the metadata records still point to the originating organization, however, the presentation is confusing and creates the impression that the RA is taking credit for datasets that belong to other organizations.

## Reason for initial solution
Aggregating all records into an RA organization was done primarily for simplicity and consistency.  Using this approach sidesteps the issue of multiple versions of the same organization being aggregated to the national catalogue and fragmenting datasets across multiple copies of the same organization.

Functionally this works quite well and is a low-maintenance approach to what is otherwise a complex problem.

## Short-term solution
At the national level, the side bar that displays the organization the dataset belongs to will be disabled in favour of a "Responsible Organizations" block that lists 1 or more organizations that have ownership of the dataset.  Presentation at the RA level will remain unchanged.  Options will be added to the CKAN configuration to allow this behaviour to be controlled at each deployment.

A pull request for the CIOOS/CKAN theme addressing this issue [is currently under review](https://github.com/cioos-siooc/ckanext-cioos_theme/pull/36). 

## Long-term solution

### Extend the definition of an Organization in CKAN
Extend the CKAN schema for organizations to include an optional field for Research Organization Registry (ROR) IDs, this can be referenced to enable deduplication efforts for organizations that have an ROR ID.

A less authoritative fallback would be to use the URL for the organization if they do not have an ROR or similar identifier to leverage.

Organizations that qualify for an ROR ID [can request one](https://ror.org/curation/), this can potentially be facilitated by engagement teams during initial integration efforts.

### Extend the definition of a Dataset in CKAN
Extend the CKAN schema for datasets to include a list of 1 or more organization IDs that have some form of ownership of a dataset.

This allows multiple organizations to be linked to a dataset without breaking existing CKAN functionality or the ability of our catalogues to interact with other CKAN instances.

### Integrate authoritative sources into Metadata form
Integrate CIOOS organization lists from CKAN catalogues and ROR into the [metadata form project](https://github.com/cioos-siooc/metadata-entry-form).  

[CKAN](https://docs.ckan.org/en/2.8/api/index.html) and [ROR](https://github.com/ror-community/ror-api) both have APIs that can be leveraged for remote calls to allow the user to search and select the proper organization when entering a dataset rather than creating unnecessary duplicates.

If the creation of duplicates can be eliminated from future integration efforts then we only need to worry about addressing the duplicates that already exist in our current catalogues.

**NOTES:**
 - ROR provides a monthly data dump of all organizations that could alternatively be used as a reference.
 - References Solutions Architecture Meeting Minutes 2020-12-09
