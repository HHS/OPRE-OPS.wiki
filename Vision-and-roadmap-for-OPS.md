## Vision 

### What will OPS do?
OPS (OPRE’s Portfolio management System) will empower managers and staff with the visibility they need into OPRE’s research, evaluation, and data activities, as well as streamline budget and administrative tasks. 

With this system, it will be easy for OPRE to plan and manage projects so they can spend less time managing the work and more time building evidence to improve the lives of children and families.

### How will we know we made things better?
As we design and build OPS, we will seek to have the following impact:
* OPRE has a single source of truth about projects that has relevant, accurate data that any staff can easily access
* Budget and administrative tasks can be completed quickly, easily, and independently
* The system can be updated and modified more efficiently and with less risk.

## Roadmap

### What approach will we take?
Our first priority is to deprecate MAPS in the next 1-2 years to avoid having redundant systems and to minimize the need for staff to go back and forth between multiple systems. This means that we will generally prioritize replacing and improving existing MAPS functionality expeditiously (e.g., managing contracts, invoices, and CANs) before investing in brand new capabilities (e.g., improved automation, project catalog, staff planning, etc), though we will build in a way that allows us to iterate towards our desired state. MAPS will not go away until OPS is ready to use.

We will build OPS with extensive input from our users to help us prioritize, design, test, and improve our solutions to meet their needs.  We will build iteratively, which means that, rather than specifying all the requirements and timelines up front when we know the least about the product, we start with the highest priority features on the list, learn and get feedback as we go, and refine our designs and adjust our plans in response. This helps ensure that OPRE gets a system that truly meets our needs and is user friendly.

From a technical point of view, we will build OPS with an emphasis on sustainability, maintainability, security, and compliance.  We will emphasize sustainability by building our in-house product ownership and technical oversight capacity.  We will try new approaches for vendor solicitation, evaluation, and oversight to help us maintain a high-quality system over time.  We will embrace security best practices to safeguard the data security of the new OPS system.  And we will partner with OCIO on a more agile compliance process. 

### What will we do first?

Broadly speaking, we will begin building OPS by focusing first on budget management.  More specifically, we will focus on enabling a basic end-to-end workflow that includes creating a project, entering a budget, executing a contract, invoicing, and tracking total spending against budget. 

This approach will allow us to tackle the workflow that represents the bulk of how OPRE engages in research and evaluation. It will also allow us to test out redesigning the data model and migrating the database before building out the system more fully.

Key features we will focus on enabling first include:
* Entering CAN information so OPRE knows how much money it is responsible for
* Creating a project that corresponds to a research or evaluation activity that OPRE is planning to do with money in the CAN(s)
* Entering contract/procurement information so OPRE knows how much money has been planned or obligated for which project activities
* Authorizing invoices to pay for services rendered
* Entering fees and shared costs that also draw down from the budget
* Viewing total amount spent (invoices plus fees/costs) compared to amount budgeted so OPRE can manage budgets for contracts, projects, and CANs

Key technical elements of this first slice include:
* Setting up development and prototyping environments into an OPRE-controlled cloud environment 
* Data migration and transformation into an OPRE-owned, non-proprietary database
* Re-architecture of the data structure and addition of data points as necessary
* Intuitive user interface to complete workflows and display and interact with the data, supported by file storage and email notifications
* Authentication service(s) to control access to the new system
* New/improved authorization model to control access to data based on project assignments

Security and compliance work includes:
* Designing and implementing technical choices for our system with ATO in mind from the start, using platforms like cloud.gov when possible to reduce the compliance work required for ATO
* Documenting system functionality and security controls starting from the very beginning, to simplify the path to ATO
* Implementing modern best practices for information security, including a zero trust security approach and automated security scanning for vulnerabilities
* Working with ACF OCIO in a collaborative way to achieve ATO, building on OCIO’s exploration of Agile best practices  

### What would we do next?
Once our basic workflow is in place, we will need to balance time spent improving this workflow against building additional workflows.  

Improvements to the basic workflow could include things like:
* Adding usability enhancements
* Simplifying steps
* Introducing automation

Additional workflows needed to have parity with MAPS include:
* Support for grants, IAAs, IDDAs, and direct obligations
* Procurement milestone tracking
* File storage

New workflows and features to deliver on the broader vision of OPS could include things like:
* Staff planning
* Budget planning
* Better support for fees and shared cost allocation
* Better support for Congressional reporting
* Integrations with UFMS and other systems of record to pull data automatically

### When is this work happening?
Approximate timeline:
June 2021 - May 2022: 18F begins build, works towards ATO
June 2022 - Sept 2022: 18F assisted acquisition, continues build
Oct 1, 2022: Target date to onboard vendor
Oct 2022 - Nov 2022: Vendor onboarding / transition
Dec 2022 - ?? : Vendor continues build
Dec 2022 - Mar 2023: 18F post-award management

Phases and key activities:
Begin Build
Build towards new & improved workflows to manage projects, contracts, invoices, and budgets
Prototypes, user interface/experience design, and usability testing
Systems design (cloud, database, tech stack, API architecture, etc)
Provision and implement required systems (cloud, database, etc)
Implement DevSecOps processes
Migrate, transform, and sync data from Oracle DB 
Support OPRE in hiring a Tech Lead
Coach OPRE on real-life agile practices
Work towards ATO

Assisted Acquisition
Product vision, strategy, roadmap, epics, user stories
RFQ & acquisitions change strategy
Vendor evaluation & selection

Post-Award Management
Onboard vendor team
Transition product and technical ownership
Advise, coach, navigate bureaucracy, de-risk

Milestones
Milestone 0: Prep & Set Up
Set up team processes; document initial tech choices; document database migration options; determine ATO initiation timeline.

Milestone 0.5: Product Vision & Roadmap
Develop an initial vision for what problems a new system is expected to address and the impact it would have. Develop a roadmap that breaks down how we will build the new system.

Milestone 1: “Hello World”
Set up a prototyping environment using the tech stack and architecture decided on in Milestone 0.

Milestone 2: Database Migration Test
Test the database migration path decided on in Milestone 0.

Milestone 3: Display Dummy Data
Develop minimal data tables and dummy data to elicit feedback on the data model.

Milestone 4: TBD
