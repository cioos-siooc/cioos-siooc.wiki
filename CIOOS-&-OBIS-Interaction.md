# **Data ingestion pipeline in OBIS** 

It is necessary to start a procedure to become a publisher in OBIS Canada and have access to the IPT.

1. Data formatting according to the Darwin Core standard
2. Using OBIS IPT to Embed Files and Create Metadata
3. Publishing the dataset in OBIS

# **Essential thoughts and questions to address** 

- If we go in the direction of OBIS, do we make Darwin Core the only supported standard for Biodiversity data by CIOOS? For example must all biodiversity data go into OBIS? Does the one that will not go in OBIS still have to follow DwC standards? 
- Will someone do a data quality / check for the biodiversity data in each RA? Or is it the partners' responsibility to do so?
- Would CIOOS become the publisher in OBIS? or should the associations or individual partners should be the publishers?
- Do we want to integrate the data into our catalogs and then send it to OBIS Canada? Or go get the data in OBIS and put it in our catalogs? Note that harvesting would hardly be possible, development time required.

# **Remarks :**

**Metadata**

Actuellement les métadonnées doivent être remplies pour le catalogue de CIOOS et dans l'IPT. It looks like there is an R tool that could be used to automate the entry of metadata in one place (R tools exist for walking between EML/ other metadata to/from IPT) the R package is called EML. Need people to explore this solution.

Will need to think about the CIOOS metadata form and how to transform / adapt it to support biodiversity data. 
Or create another one adapted for biodiversity and give the partner the choice to choose the form to be filled out for CIOOS according to their type of data? 1 metadata form for physical, chemical and other type of data, and corresponding to ISO 19115 standard. 1 metadata form for biological data corresponding to EML standard.

# **Case Study :**

**The St.Lawrence Region (SLGO actual pipeline --- the way to OBIS)**

1. We receive a partner request to share biodiversity data in our catalog.
2. We support and help them in formatting their data to meet Darwin Core standard (for our catalog, but also for OBIS).
3. We go through a minimum quality control process (That all the mandatory fields are present, the data well structured, the geographic coordinates are correct, etc).
4. We integrate the data and metadata in our catalog to create a dataset. All under their organizational banner.
5. If they wish we can do the same process with their data in Obis Canada via the IPT.

We will have various pipelines for integrating biodiversity data according to the different partners. Here are some examples : 
- Some partners will integrate their data directly into OBIS and share the links with us. 
- Others will not have the skills or the manpower to do it and will ask us to do it for them. 
- Maybe some partners will not want to see their data in OBIS, it will be hosted with us in Darwin Core format. 
- In some cases we will have the hosted data and a link to OBIS.

We don't know yet what will be the preferential way, but we are open to several scenarios.

**Atlantic Region (actual pipeline --- the way to OBIS)**


**Pacific Region (actual pipeline --- the way to OBIS)**
