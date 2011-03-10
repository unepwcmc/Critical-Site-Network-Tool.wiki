# Update Procedures
## Background
The original aim of the Critical Site Network tool was to live link the tool to the constituent datasets using Web Services (i.e. to the original data providers, so for example if a protected area is updated at UNEP-WCMC then this updated protected area is immediately visible in the CSN tool with no additional work). This approach has a number of benefits the most important of which is the long term sustainability of the tool. 

However, the tool does not currently use a live link to the constituent datasets yet, although this may come in future developments when the data providers have the necessary Web Services in place. Therefore the current process for updating is via a number of update procedures depending on the data. These have not been automated and so each one requires a set of sets that need to be manually done. However, having said that the database has been designed to be virtually fully normalised so nearly all data updates will be straightforward. In nearly all cases a single update to a record will cascade through the database without any additional steps. 

The steps below outline the overall update procedures for new data relating to Critical Sites, Important Bird Areas, International Waterbird Counts, Protected Areas etc. In nearly all cases a simple amendment in SQL Server is all that is necessary where a data change is needed. If new records are to be appended then the procedure is more complicated. The first step in these cases is to reconcile the new data into the table before any of the following update procedures are followed. For example, if a new set of IWC sites are acquired and need to be updated, there will be a number of queries that will need to be run to reconcile the new records with the existing data before the related counts can be considered.

After the ArcSDE database has been updated (the production database) the file geodatabase (publication database) that is used in the map services will need to be updated. This is done by simply running the geoprocessing script here 'E:\GISData\CSN\CSN Tools.tbx\Copy SDE to File Geodatabase'. This stops the map services, copies the new data across and adds the relevant indexes to the feature classes and tables and then restarts the map services.

NOTE: This documentation is subject to change and will be significantly updated when the first update of the data in the CSN tool is done.

## Update procedures
### Critical Sites data

* Create new SITEPOINT records that are the lat/long of the centroids for all new site
* Create new SITEPOLYGON records that are the polygons for all new polygon sites
* Update IsPoly to TRUE if the site is a polygon (this is a query)
* Update IsIBA to TRUE if the site is an IBA (this information comes from Birdlife)
* Update IsCSN to TRUE if the site is a CSN site (i.e. FLYWAY_SITE_ESTIMATE.CSN1 or CSN2 is true for that site)

### Important Bird Areas
The update procedure is identical to that of the Critical Sites

### Species flyway polygons
If new species flyway polygons are created then the data in FLYWAYPOLYGONS will have to be updated and the table that holds information on which flyways occur in which countries will also need to be updated. This table is produced using an overlay analysis between the species flyway polygons and the country boundaries. The results of this analysis should go into the FlywayCountry table.

### Species data
All of the species count data for critical sites and IBAs is updated automatically through views and spatial views so there are no additional processing steps that need to be done when importing new species data.

### Flyways data
The one exception to data updates is currently in the Flyways table. If the flyway name is updated then the Name will also need to be updated in the FLYWAYPOLYGON feature class. The change will cascade to all other views.

### Protected areas and/or Ramsar data
These datasets are snapshots of other dynamically changing datasets that will need to be updated on an ad hoc basis whenever the source datasets are updated. The long-term vision of the project is to link dynamically to the protectedplanet.net website so that the data comes directly from there in the future. For now, a manual update to the feature classes are required.

### International Waterbird Census data
This is the most involved update procedure. The IWC sites have a large amount of count data that needs to be updated whenever the IWC sites themselves are updated. So once the IWC sites are updated, the counts tables need to be regenerated. The overall procedure is as follows:

* The counts need to be summarised for sites (i.e. using the SiteRecID) and year
* A table of all of the NULL counts needs to be created based on unique visits to sites
* This table needs to be created for the IWC time-series data