# Database Description
## Architecture
The database architecture for the Critical Site Network tool uses a Production/Publication model using an ArcSDE production database in SQL Server and a File Geodatabase as the publication database. This is for two reasons: firstly, to ensure service continuity as the SDE instance may be periodically updated; and secondly, for performance reasons - File GDB are actually faster the ArcSDE databases when you are publishing simple non-versioned data. The SQL Server database is SQL Server 2008 R2 Web Edition runnning on the same machine as the web application. This database has a set of native SQL tables and views which are used in the SOAP services (see [[SOAP Services Description]]) and also a set of SDE Feature Classes and Tables which are used in ArcSDE. All of these objects belong to the SDE user. This production database is copied to the file geodatabase that is used in the web map services using the geoprocessing tool in 'E:\GISData\CSN\CSN Tools.tbx\Copy SDE to File Geodatabase' (see [[Update Procedures]]).

In general terms the database comprises the following components:
* Core tables managing non-spatial data, e.g. species, sites, flyways, count data
* Spatial datasets that manage the point and polygon locations for sites (CSN, IBA and IWC), species flyways and ranges
* ArcSDE spatial views that link non-spatial and spatial data together for publishing as a set of Map Services for use in the CSN tool - this ensures that the key information is only managed in one location

## Documentation
Documentation for the tables, views and spatial views has been produced using SQLDog and is available here: [http://dev.unep-wcmc.org/csn/dbDocs/index.html](http://dev.unep-wcmc.org/csn/dbDocs/index.html). The following naming conventions have been used in the database objects:

* All views are prefixed with V.
* All spatial views in ArcSDE are prefixed with SV.
* All of the tables that are used in the filters are prefixed with F and the filter link tables have a a _LINK suffix.

## Security 
The SQL Server Database is available on \\wcmc-gis-03\ using the instance name'SQL2008WEB'. The database uses mixed authentication and the SDE user is the owner of all of the database objects. Passwords for the sa and sde users are available from the IT section.

## Backup and Recovery
The SQL Server Database is not updated on a regular basis and so backups are done on an ad hoc basis as and when they are needed. 

