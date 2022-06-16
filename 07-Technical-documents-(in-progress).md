## OPS prototype

[OPS prototype codebase repo](https://github.com/HHS/OPRE-OPS#readme)
 
[Docs folder in OPS prototype repo](https://github.com/HHS/OPRE-OPS/tree/main/docs)

## MAPS legacy system

[MAPS legacy codebase repo:](https://github.com/HHS/MAPS-app) An archive of MAPS code for reference

[Entity Relationship (ER) Diagram of MAPS database](https://app.mural.co/t/gsa6/m/gsa6/1622608829832/7942234b6970eb2f5b43ed8a5e318f82d0e64893?sender=uee0b76a5e5c1c923aa967430)

[Map of the MAPS database](https://docs.google.com/spreadsheets/d/1WtYMTCozmxD5HDbfLK5PiQXPBsZTdWwBRuH4xn13KV0/)

[Data dictionary](https://docs.google.com/spreadsheets/d/1WtYMTCozmxD5HDbfLK5PiQXPBsZTdWwBRuH4xn13KV0/edit?usp=sharing)

## Architectural and technical decisions

OPRE has made some initial architectural and technical decisions for the new OPS tool:
* The new tool will be hosted in an OPRE-owned [cloud.gov](https://cloud.gov/) organization
* The new tool will use a repository inside the [HHS-owned GitHub organization](https://github.com/HHS/) for version control
* The new tool will use an OPRE-owned S3 bucket for file storage
* The new tool will use the [HHS-owned CircleCI organization](https://app.circleci.com/pipelines/github/HHS/OPRE-OPS) for continuous integration and continuous deployment
* The new tool will use a modern, open-source database for all application data storage. Examples include, but are not limited to, PostgreSQL and MySQL. OPRE and the vendor team will make the final choice.
* The new tool will be built using a modern, open-source web framework. Examples include, but are not limited to, Django or Ruby on Rails. OPRE and the vendor team will make the final choice.