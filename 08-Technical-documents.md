# OPS prototype

[OPS codebase repo:](https://github.com/HHS/OPRE-OPS#readme) A prototype in Python and Django
 
[Docs folder in OPS prototype codebase repo:](https://github.com/HHS/OPRE-OPS/tree/main/docs) Engineering practices and guides

[High level Architecture](https://github.com/HHS/OPRE-OPS/tree/main/docs/arch/HHS-ACF-OPS-Architecture-cloud.gov-infra.png)

[Generic OPS App Architecture](https://github.com/HHS/OPRE-OPS/tree/main/docs/arch/HHS-ACF-OPS-Architecture-cloud.gov-infra.png)

# MAPS legacy system

[MAPS legacy codebase repo:](https://github.com/HHS/MAPS-app) An archive of MAPS Java code for reference

[Technical evaluation of MAPS (PDF):](files/Technical%20Evaluation%20Summary%2005_12_21.pdf) The GSA/18F team's technical evaluation of MAPS in May 2021.

[MAPS database entity relationship diagrams (PDF)](files/MAPS%20database%20Entity%20Relationship%20Diagrams%20(ERD).pdf) / [(Mural):](https://app.mural.co/t/gsa6/m/gsa6/1622608829832/7942234b6970eb2f5b43ed8a5e318f82d0e64893?sender=amymok9512) Hand-made diagrams to show each database table and how it connects to its immediate neighbors. There are 88 tables; each table is on an 8×11 grid. 

[MAPS database schema diagram (PDF):](files/MAPS%20database%20schema%20diagram.pdf) Automatically-generated diagram of the entire MAPS database schema with all tables connected in one big diagram. It's the same database schema as the above, but might not be as easy to follow.

[Browsable data model (zip of html content)](https://github.com/HHS/OPRE-OPS/files/9067421/maps-data-model-html.zip)



[Data dictionary (spreadsheet):](files/Data%20Dictionary.xlsx) Definitions and context for terms used in the database. One tab for each table in the database. (88 tabs!) Still WIP.

# Architectural and technical decisions

OPRE has made some initial architectural and technical decisions for the new OPS tool:
* The new tool will be hosted in an OPRE-owned [cloud.gov](https://cloud.gov/) organization
* The new tool will use a repository inside the [HHS-owned GitHub organization](https://github.com/HHS/) for version control
* The new tool will use an OPRE-owned S3 bucket for file storage
* The new tool will use the [HHS-owned CircleCI organization](https://app.circleci.com/pipelines/github/HHS/OPRE-OPS) for continuous integration and continuous deployment
* The new tool will use a modern, open-source database for all application data storage. Examples include, but are not limited to, PostgreSQL and MySQL. OPRE and the vendor team will make the final choice.
* The new tool will be built using a modern, open-source web framework. Examples include, but are not limited to, Django or Ruby on Rails. OPRE and the vendor team will make the final choice.