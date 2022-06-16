## OPS prototype

[OPS prototype codebase repo](https://github.com/HHS/OPRE-OPS#readme)
 
[Docs folder in OPS prototype repo](https://github.com/HHS/OPRE-OPS/tree/main/docs)

## MAPS legacy system

[MAPS legacy codebase repo:](https://github.com/HHS/MAPS-app) An archive of MAPS code for reference

[Database diagram](https://app.mural.co/t/gsa6/m/gsa6/1622608829832/7942234b6970eb2f5b43ed8a5e318f82d0e64893?sender=uee0b76a5e5c1c923aa967430)

**Add zip of the Data and Schema/Schema folder

** Add Entity Relationship (ER) Diagrams

Diagram of the database

## Architectural and technical decisions

OPRE has made some initial architectural and technical decisions for the new OPS tool:
* The new tool will be hosted in an OPRE-owned cloud.gov organization
* The new tool will use a repository inside the HHS-owned GitHub organization for version control
* The new tool will use an OPRE-owned S3 bucket for file storage
* The new tool will use the HHS-owned CircleCI organization for continuous integration and continuous deployment
* The new tool will use a modern, open-source database for all application data storage. Examples include, but are not limited to, PostgreSQL and MySQL, and a final choice will be made by OPRE and the vendor team.
* The new tool will be built using a modern, open-source web framework. Examples include, but are not limited to, Django or Ruby on Rails, and a final choice will be made by OPRE and the vendor team.