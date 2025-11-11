# oracle-spatial-library-system

This project demonstrates the use of Oracle Spatial technologies to build a geospatial database for managing information about public libraries in Romania.
Using the SDO_GEOMETRY data type, the system supports spatial queries such as finding nearby libraries, calculating distances, and analyzing geographic regions.

The database includes four main tables:

Biblioteci – stores library data (name, address, county, coordinates, and spatial column geom)
Cititori – stores reader data (name, address, reader type, geom for location)
Carti – stores books and links them to libraries (id_biblioteca)
Imprumuturi – tracks loans between readers and books, including dates and status

Relationships are enforced through primary/foreign keys and integrity constraints.

By integrating spatial components, the system enables:

Proximity analysis between libraries and readers
Regional distribution studies
Calculation of spatial distances and coverage areas

Technologies: Oracle Database with Oracle Spatial AND SQL / PL/SQL

Note: The documentation is written in Romanian.
