## Who is 18F?
18F is an office within the General Services Administration (GSA) that partners with agencies on projects like modernizing software development processes, improving public-facing services like websites, and digitizing and streamlining internal systems. We’re a team of engineers, product managers, designers, and acquisition specialists. 

## Why did OPRE bring the 18F team in? 
OPRE started working with 18F in March 2021 to assess the sustainability of MAPS (a 12-year-old system) from a technical, security, usability, and cost perspective and get advice on what OPRE should do with the system moving forward. 

## What did 18F recommend? 
18F recommended that OPRE rebuild rather than improve upon MAPS. 18F assisted OPRE in getting a vendor to build and maintain the system and maintain it long-term. During this phase of work, 18F learned that OPRE had several other tasks that they wanted to be able to do more easily that had to do with managing their research projects and staff. Together, we aligned on an expanded vision for the new system, which they have named OPRE’s Research Portfolio management System (OPS). 

## First phase of 18F work (March 2021 - May 2021)

### What did 18F find? 
18F found that MAPS is not very easy to use or easy to change/adapt. [Read their technical evaluation](https://docs.google.com/document/d/1d2jNvkGo7pvSEiGQqEaWirSvESbmuoQYwQ7vTmTHSR8/edit) (add PDF link?) of the legacy MAPS system for more details. Below is a summary:

**Product and usability:**
* MAPS is a significant improvement over the paper-based processes OPRE used previously, so it serves worthwhile value.
* Users find MAPS to be extremely confusing and frustrating to use.
* MAPS is missing key functionality that causes people to implement individual workarounds, which are becoming increasingly untenable. 

**Vendor:**
* OPRE has poor insight into the vendor’s work, estimates, and charges.
* It is difficult for OPRE to make changes to the system. 

**Technical and security:**
* MAPS relies on a number of systems that are in the vendor’s control (e.g., the vendor’s AWS, Oracle, and Twilio licenses), which is a risk for OPRE.
* It would be time-consuming and expensive to re-platform and re-ATO. 
* The extensibility and reusability of the code base is poor due to lack of documentation and tests. 

### What did 18F recommend? 
18F recommended that OPRE rebuild a new MAPS rather than replatform and improve the existing system. 

In addition, 18F recommended that OPRE design the new system with extensive user input and following modern development practices that promote sustainability and modularity. 18F also recommended that OPRE use an assisted acquisition to source an agile vendor, and develop or acquire product and technical leadership on the government side to oversee the vendor’s work. 

### Then what? 
OPRE asked 18F to stay on to implement those recommendations.

## Second phase of 18F work (X 2021 - July 2022)

18F identified a first slice of work, focused on budget planning and management, that would allow us to tackle several key user pain points, de-risk a major technical hurdle, and provide us a solid foundation for subsequent development work.

There have been several work streams within the build to buy phase of the project: 
* Database migration work: Determine how to migrate data out of the vendor’s Oracle database on their AWS into an OPRE-owned environment, ideally ACF or HHS AWS.  Explore the use of AWS Database Migration Service with VPC Peering to migrate and set up ongoing data migration.
* Infrastructure work
* Product vision, research, and design work: Define the functionality that OPS will need to provide, as well as intended outcomes; break down the first slice of work to enable development to start; understand user needs and workflows to define requirements; prototype data models; and design wireframes to test hypotheses and refine requirements.
* ATO work: Begin discussions with OPRE about starting the ATO process early; understand the OCIO intake process.

### Then what? 
In November 2021, 18F conducted a project audit in response to a new direction announced at the TTS level and, as a consequence, this project’s end date was moved up from Nov 2022 to July 2022. The team regrouped and decided to recommend that we pivot from building to focus on vendor acquisition so that we could leave our partners in the best position possible to continue the work without us.  The partner agreed.

## Acquisition phase of 18F work
18F moved up the acquisition timeline and focused first and foremost on ensuring we left OPRE with a well-qualified vendor who is set up for success and who OPRE is empowered to manage.

### What are the key deliverables? 

**OPS procurement:** Ensure OPRE has a well-qualified vendor to build OPS, the vendor is set up for success, OPRE is empowered to manage them, and OPRE can keep the lights on with MAPS
* OPS RFQ, vendor evaluation and selection, post-award management
* Documentation / vendor hand-off
* Partner coaching
* Cloud.gov procurement (facilitate the connection)
* MAPS O&M contract (light advice on language)

**Tech Lead hiring:** Ensure OPRE is empowered to oversee the vendor’s work
* Billable labor category, draft PD, candidate evaluation and selection
* Coaching

**OPS progress:** Continue to demonstrate some progress with OPS to OPRE staff
* Prototyping: wireframes, mockups, data models, user testing
* Database: Documentation for test migration of dev DB
* Infra: CD pipeline for deployment to staging on cloud.gov

## Goals & Impact

OPRE’s top 3 goals (as described in the partner kickoff):
* Increase capability for OPRE to own the product, avoid vendor lock-in, and effectively select and manage a quality vendor
* Have a system that will be easier to modify and maintain as needs change and won’t be reliant on a single point of failure
* Have a system that will make it easier for the team to do their jobs, with a simpler interface, flexible and streamlined processes, and more automation

The project impact that 18F identified as hoping to have: 

**Evidence-based, user-responsive decision making and prioritization**
* Partner conducts design research and makes product or service decisions based on their findings
* Helped partner be strategic about spending money by understanding what they really need

**Sustainable systems**
* Code is better and easier to maintain
* Time or cost to make regular changes is reduced

**Agile contracts**
* Reduced vendor lock-in (e.g., agile contracting, shorter periods of performance)
* Vendor or in-house team (inc gov’t product owner) is in place to support product long term
* Partner is more confident in their ability to manage work than at the beginning of the project and decisions can be made independently of vendors

