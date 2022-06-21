# What are CANs and why do they matter?

OPRE needs to know about, track, and manage all the money that is available to them and that they are responsible for.  They need to ensure that they have "spent" (obligated) all the money they are responsible for.

The Common Accounting Number, or CAN, is how OPRE knows what money is available to them.  It is how a source of / authority for money is represented in HHS's official financial management system of record (UFMS).

## CANs module

[CANs module (spreadsheet)](files/OPS%20CANs%20module.xlsx)

This is a summary of research on CANs, the current state, and implementation plans for OPS, including user stories and hypothesized data model, prototypes and user testing, and resulting decisions about implementation.

# What's the relationship between CANs, projects, contracts, and budget lines?

[Relationship diagram (PDF)](files/OPS%20relationship%20diagrams%20(Project%2C%20agreement%2C%20CAN%2C%20etc).pdf) / [(Mural)](https://app.mural.co/t/gsa6/m/gsa6/1631633871588/53a7b80180aa8f340f80adafc1a69868c72125a3?sender=erinstrenio1697)

This diagram shows the relationship between CANs, projects, contracts, budget lines, etc. One CAN will typically fund multiple agreements, which will usually have more than one budget line.

[OPS contracts module (PDF)](files/OPS%20Contracts%20Module.pdf) / [(Mural)](https://app.mural.co/t/gsa6/m/gsa6/1634309614555/c892c4fd080f7356534a1e2ec7cddf672f853f6a?wid=0-1642961913527?sender=erinstrenio1697)

Moving forward, OPRE would like for OPS to have a concept of a "project" and a concept of a "contract" different from how these are related in MAPS.  This module focuses on how split out workflows and optimize the workflow between budget management tasks and procurement-related (contracts) tasks.

# CAN wireframes

* [Screens (Figma)](https://www.figma.com/file/PKFlN0Bq23KkpNI325XSZk/OPS-CAN-wireframes?node-id=1366%3A4240) 
* [Annotated wireframe screens (PDF)](files/OPS%20View%20a%20CAN%20Annotated%20wireframes%20(April%202022).pdf) / [(Mural)](https://app.mural.co/t/gsa6/m/gsa6/1651089048187/46902f123fe87d4ca831628a5136d5e5ed33bfb4?sender=erinstrenio1697) - WIP
* [Clickable prototype (Figma)](https://www.figma.com/proto/PKFlN0Bq23KkpNI325XSZk/OPS-CAN-wireframes?node-id=1377%3A9247&scaling=min-zoom&page-id=1366%3A4240&starting-point-node-id=1377%3A9247) of the same screens

# User research on CANs

* [Round 1: Research plan and synthesized learnings (PDF)](files/OPS%20user%20research_%20View%20a%20CAN%20(R1%20Nov%202021).pdf)
* [Round 2: Research plan (PDF)](files/OPS%20user%20research_%20View%20a%20CAN%20(R2%20April%202022).pdf)

The goal of round 1 research (conducted November 2021) was to: 
* Test our hypotheses for the scenarios in which a user would log into OPS and view the CANs they manage
* Describe the tasks or questions that they would use this view to complete or answer
* Identify gaps in the information we plan to provide
* Identify the hierarchy of importance of the information displayed
* Identify potential changes to our current designs
* Identify the ways in which these users needs for these views differ from those of the budget team

The goal of round 2 research (scheduled for June 2022) would be to: 
* Document the most common scenarios in which a user would log into OPS and view the CANs they manage (Division Director, Deputy Division Director, Team Lead)
* Identify whether the info displayed on this page would allow a user to accomplish the tasks they need to
* Identify gaps in the information we plan to provide
* Explain how the info on the page would be used by different users
* Identify potential changes to our current designs
* Distinguish what information should be available on the main view vs. accessible via download, links, etc.