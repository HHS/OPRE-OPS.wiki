## OPS prototype

[OPS codebase repo:](https://github.com/HHS/OPRE-OPS#readme) a prototype in Python and Django
 
[Docs folder in OPS prototype codebase repo:](https://github.com/HHS/OPRE-OPS/tree/main/docs) engineering practices and guides

## MAPS legacy system

[MAPS legacy codebase repo:](https://github.com/HHS/MAPS-app) An archive of MAPS Java code for reference

[Technical evaluation of MAPS (May 2021)](https://docs.google.com/document/d/1d2jNvkGo7pvSEiGQqEaWirSvESbmuoQYwQ7vTmTHSR8/edit)

[MAPS database Entity Relationship Diagrams (ERD):](https://app.mural.co/t/gsa6/m/gsa6/1622608829832/7942234b6970eb2f5b43ed8a5e318f82d0e64893?sender=uee0b76a5e5c1c923aa967430) Hand-made diagrams to show each database table and how it connects to its immediate neighbors. There are 88 tables; each table is on an 8×11 grid.

[MAPS database schema diagram:](https://drive.google.com/drive/folders/1qpnaLrNm2r_PTqR72HJ1wGCyKEfjSVWD) An automatically-generated diagram of the entire MAPS database schema with all tables connected in one big diagram. It's the same database schema as the above, but a little harder to follow.

[Data dictionary:](https://docs.google.com/spreadsheets/d/1WtYMTCozmxD5HDbfLK5PiQXPBsZTdWwBRuH4xn13KV0/) Definitions and context for terms used in the database. One tab for each table in the database. (88 tabs!) Still WIP.


## Architectural and technical decisions

OPRE has made some initial architectural and technical decisions for the new OPS tool:
* The new tool will be hosted in an OPRE-owned [cloud.gov](https://cloud.gov/) organization
* The new tool will use a repository inside the [HHS-owned GitHub organization](https://github.com/HHS/) for version control
* The new tool will use an OPRE-owned S3 bucket for file storage
* The new tool will use the [HHS-owned CircleCI organization](https://app.circleci.com/pipelines/github/HHS/OPRE-OPS) for continuous integration and continuous deployment
* The new tool will use a modern, open-source database for all application data storage. Examples include, but are not limited to, PostgreSQL and MySQL. OPRE and the vendor team will make the final choice.
* The new tool will be built using a modern, open-source web framework. Examples include, but are not limited to, Django or Ruby on Rails. OPRE and the vendor team will make the final choice.