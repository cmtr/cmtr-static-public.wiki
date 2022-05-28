# Introduction

Having a Public Website is a minimum requirement for most Companies and Enterprises (and some people). One characteristic of these sites is that they do not experience much traffic, but still have to provide the user the experience they are used to from bigger web sites. This means high availability and low latency. Another characteristic of these sites is that the content is rarely changed once created, and when changed, only by a few people with high knowledge about the pages content and structure. 

It is many Low or No Code Website hosting services that cater to this customer segment. We often see that when the page is visited infrequently, the first load time may be very high. This is usually because the host have to spin up the instance first. A different key problem with many of these, is that they have low - but annoying - operational cost. From a business point of view, the time saving of these services offer more than offsets the cost, but they may not be a good choice for projects with limited financial budgets, but high time budgets (free labour). 

## Situational Statement

According to the [6 Pillars of the AWS Well Architected Framework](https://aws.amazon.com/blogs/apn/the-6-pillars-of-the-aws-well-architected-framework/) the CMTr Public Website is designed for Reliability and Cost Optimisation. Reliability in regards to user facing uptime and Cost Optimisation in regards to infrastructure cost (the time spent developing and maintaining it is not considered as this is hobby time).

### Product Situational Statement

#### Product Requirements

The following details the high level Business and Stakeholder requirements to the Product as of **May 23rd 2023** and will act as the base line for this Product Situational Statement.

##### Business Requirement
* **As a** Business Owner, **I want** to be able to publicly showcase how we are, what we stand for, and why we exist, **so that** both people familiar and unfamiliar with us have an opportunity to know us.
	* **Decision:** Accepted
	* **Status:** Done 
	* **Comment:** Pre-existing Functionality
	* **Assessment:** Satisfactory 
		* The public facing web page show the required content and have the minimum required user experience.
		* Initial loading of the page is slow due to resources required to render and the size of images. This could be improved
* **As a** Business Owner, **I want** to detailed show case the expertise of company, **so that** existing and potential clients can feel assured that there is substance to our promises.
	* **Decision:** Accepted
	* **Status:** Done 
	* **Comment:** Pre-existing Functionality
	* **Assessment:** Satisfactory
		* The public facing web page have a publication section for show casing misc. content too
* **As a** Business Owner, **I want** to detailed show case the expertise and experience of our employees, **so that** existing and potential clients can get a understanding of our individual consultants potential value contribution.
	* **Decision:** Deferred
	* **Status:** Not Started
	* **Assessment:** Not satisfactory - workaround provided
		* The public facing web page direct to the individual employees LinkedIn pages which in turn show case their expertise and experience.
* **As a** Business Owner, **I want** to have little to no recurring external charges for the product, **so that** I can leave it unattended and only work on it when I have spare time.
	* **Decision:** Accepted
	* **Status:** Done
	* **Comment:** Pre-existing Functionality
	* **Assessment:** Satisfactory
		* The primary recurring cost is the yearly renewal of the domain register. 
		* The cost associated with hosting the web page in AWS S3 is minimal.
		* The equipment used to build and develop the solution does not require any additional cost.
* **As a** Business Owner, **I want** our public content to be reusable or useful for others, **so that** we show that we practice what we preach.
	* **Decision:** Accepted
	* **Status:** Not stated
	* **Assessment:** Not satisfactory
		* The solution is only know to the people that made it. Although some of the principles could be reverse engineered, it does not allow for easy 
* **As a** Business Owner, **I want** it to be easy for potential clients to contact us, **so that** we do not miss opportunities to grow the business.
	* **Decision:** Accepted
	* **Status:** Not stated 
	* **Assessment:** Not satisfactory - missing functionality
		* The public facing web page lists contact information which allows potential clients to contact.
		* The public facing web page has a contact form, but it is not connected to any backend. This may cause user discomfort as has no functionality to "fake" a missing backend or provide user feedback about its lack of functionality.

##### Stakeholder Requirement
* **As a** Tech Lead, **I want** the solution to have minimal operational maintenance needs, **so that** I can confidently can focus my efforts on other initiatives while being assured the solution is operational.
	* **Decision:** Accepted
	* **Status** Done 
	* **Comment:** Pre-existing functionality - use of static file hosting
	* **Assessment:** Satisfactory
		* The solution is statically hosted and does not require any interventions in order to continiue operating.
* **As a** Tech Lead, **I want** the deployment of the solution to have minimal operation needs, **so that** I can trust that the content creator can do the job without my help.
	* **Decision:** Accepted
	* **Status** Done
	* **Comment:** Pre-existing functionality - Bash Deployment Script
	* **Assessment:** Not satisfactory
		* The solution can today only be deployed by the Tech Lead (as the bash script is run locally through the terminal)
		* The script can be automated to run as a chron job on a dedicated server, but the dedicated build server is not been provided the appropriate credentials for this.
		* Extending the CMS model usually requires code change to the model builder code, which the tech lead have to implement
* **As a** Content Creator, **I want** the content to be reusable in many contexts, **so that** I don't have to repeat my efforts and spend considerable time managing the same content.
	* **Decision:** Accepted
	* **Status** Done
	* **Comment:** Using Markdown
	* **Assessment:** Satisfactory - needs improvements
		* The content is reusable, but there is high coupling between the CRM content structure and the templates used. 
		* Extending the CMS model usually requires code change to the model builder code, which the tech lead have to implement.
		* As the amount of content have grown keeping control of the relations is becoming increasingly difficult.
* **As a** Content Creator, **I want** to be able to reuse stock photos, image tags and descriptions, **so that** I don't have to repeat myself.
	* **Decision:** Accepted
	* **Status** Done
	* **Comment:** Pre-existing functionality - JSON file
	* **Assessment:** Satisfactory - needs improvements
		* The stock photo meta data is saved in a custom JSON file and requires a that the corresponding photos is stored in a given location.
		* A custom script is developed and stored the photo folder for forcing the pictures to only have lower case names
		* As the amount of stock photos grow keeping control of the relations is becoming increasingly difficult.
		* The current solution only accepts one picture size which is affecting the load time of the page towards the user.
* **As a** Content Creator, **I want** to be able to define and inject graphical content using PlantUML, **so that** I can refine the content without having to re-render, update image, and know where it is used.
	* **Decision:** Deferred
	* **Status** Not Started
	* **Assessment:** Not Satisfactory
		* No support for this is provided
		* Seems to be a popular request online and many potential hacky was of doing it.
		* Important in order to propperly display relations, architectural setups, etc. required to meet the business objective of displaying the company competence and expertise.
* **As a** Content Creator, **I want** to be able to set into production content changes without the help from the Tech Lead, **so that** that the business can use the Tech Leads time at more value creating efforts.
	* **Decision:** Accepted
	* **Status** Done
	* **Comment:** Pre-existing functionality - Bash Script 
	* **Assessment:** Not satisfactory
		* The solution can today only be deployed by the Tech Lead (as the bash script is run locally through the terminal)
		* The script can be automated to run as a chron job on a dedicated server, but the dedicated build server is not been provided the appropriate credentials for this.
		* Extending the CMS model usually requires code change to the model builder code, which the tech lead have to implement
* **As a** Content Creator, **I want** to be able to see the effects of my changes in a safe manner before publishing, **so that** I don't inadvertently publish erroneous or bad content.
	* **Decision:** Accepted
	* **Status** Done
	* **Comment:** Pre-existing functionality
	* **Assessment:** Not satisfactory
		* The solution can today only be deployed by the Tech Lead (as the bash script is run locally through the terminal)
		* The script can be automated to run as a chron job on a dedicated server, but the dedicated build server is not been provided the appropriate credentials for this.
		* Extending the CMS model usually requires code change to the model builder code, which the tech lead have to implement
* **As a** Potential Client, **I want** to easily be able to contact the business, **so that** we investigate if we have a opportunity to cooperate.
	* **Decision:** Accepted
	* **Status** Not stated
	* **Assessment:** Not satisfactory - missing functionality
		* The public facing web page lists contact information which allows potential clients to contact.
		* The public facing web page has a contact form, but it is not connected to any backend. This may cause user discomfort as has no functionality to "fake" a missing backend or provide user feedback about its lack of functionality.


#### Assessment

Most of the high impact **Business Requirements** meets minimum requirements (although some through a workaround). The most critical - from a user and image factor - is the missing functionality associated with the contact form. This should be top priority to establish.

Most of the **Stakeholder Requirements** is Not Satisfactory as it have a low degree of user focus. The Tech Lead in particular is critical to all deployments. As the solutions grows in complexity and a focus on separating the roles of the Tech Lead and Content Creator becomes clearer, this needs to be addressed. The main objective should be to liberate the Tech Lead from a publication event.


### Architectural Situational Statement

It is currently a combination of:
* a Node Express.JS web server for rendering and content testing
* a GitHub Repository for Content Management with a content three builder
* a Web Crawler Utility to scrape the web server to static files and modifying URL endpoints to satisfy static hosting  
* a bash CI/CD Pipeline to monitor applicable GitHub Repositories for changes and push to production.
* AWS S3 Static Hosting with AWS Route 53 Routing (and previously CloudFront for HTTPS)

It currently consist of 4 Github Repositories with the following primary functions and responsibilities:
* [page-crawler](https://github.com/cmtr/page-crawler)
	* **Function:** Crawls, scrapes and converts a dynamic web page to static files which can be hosted on a static file hosting service.
	* **Language:** JavaScript, Node.JS
	* **Assessment:** Needs refactoring or replacement
		* The functionality has its origin as a Spike - for testing out some concepts - and has never been intended for production. 
		* Accordingly none of the functionality is documented.
		* The scripts uses custom logic which could be replaced by base Node functionality or library frameworks.
		* The maintainability and extendability of the functionality is low and could cause a security risk if not run in very isolated environments. 
* [public](https://github.com/cmtr/public)
	* **Function:** Represents the View and Controller of the MVC-pattern as well as Static Content Host. 
	* **Language:** JavaScript, Node.JS, Express.JS, HTML, EJS
	* **Assessment:** Needs enhancement
		* This both functions as a static host and a rendering service. This results in allot of duplicate data traffic in the deployment phase.
		* It can be enhanced to be it's own service for hosting the web site.
		* Has potential, but needs enhancements,
* [cms-public](https://github.com/cmtr/cms-public)
	* **Function:** Represents the Model of the MVC-pattern
	* **Language:** JSON, JavaScript, Node.JS
	* **Assessment:** Needs refactoring or replacement
		* The Model has an accidental architecture and design. It start by decomposing a web site template, separating the content from the presentation. As new pages was added, the original single file was split into several files with logic combining them. This further was extended to include the import of text (Markdown) files. 
		* The complexity of the Model have grown as the content have grown. This is making it more and more difficult to extend.
		* The logic to build the three has been written using functional programming without documentation. This has allowed for problems to be solved as the occurred, but have left the transformation as whole of it totally obfuscated. 
		* The Github Repository solution is a good and cheap way to get out the door, but becomes too difficult to manage when the amount of data grows. It should be replaced with a NoSQL database.
* [public-deploy](https://github.com/cmtr/public-deploy)
	* **Function:** Checks for changes to the Main Branches of the above repositories, and on change do a complete scrape of a new local instance.
	* **Language:** Bash
	* **Assessment:** Needs replacement
		* The current Bash Script does achieve its objective when it is triggered from the correct folder on a computer with the right folder setup and AWS Client installed and configured with correct credentials
		* The script is designed to run as a chron job on a dedicated build server, but this functionality has not been tested
		* The script will always upload all the files to the Production AWS S3 repository. This causes additional traffic and results in orphan files - pages or images - in the AWS S3 bucket which could be accessed (if you knew about them).
		* Does not support deleting pages

#### Assessment

The solutions and architecture clearly shows that it's developed without much concern under agile conditions with focus on solving individual problems as the come. As it has grow, this have resulted in technical debt that needs to be addressed in order to be extended with additional functionality. The two most messy components that needs addressing is the extraction (page-crawler) and the cms (content).


### Architecture Requirements

According to the [6 Pillars of the AWS Well Architected Framework](https://aws.amazon.com/blogs/apn/the-6-pillars-of-the-aws-well-architected-framework/) and [Product Requirements](https://github.com/cmtr/cmtr-static-public/wiki/Product-Requirements) the solution should have the following design priorities.

| Pillar | Priority | Reasoning |
| --- | :---: | --- |
| Operational Excellence | **High** | The solution should require minimal operational involvement and no day-to-day activities. |
| Security | **Low** | All content is public and suppliers have limits associated with the (free) processing resources. The consequences of an attack is low. |
| Reliability | **High** | Visitors may be infrequent and first time visitors. It is important to provide a positive first impression. There may not be a chance for a second. |
| Performance Efficiency | **Low** | The user facing reliability is high and performance is important to provide an outward facing good experience. The same courtesy is not afforded to the maintainers and developers of the solution. The frequency of update is low, as is the time of a update to become live. |
| Cost Optimisation | **High** | Time for developing the solution is valued low (hobby), but the cost of operating is valued high. The solution should have little to no operational costs in case it is shelved for extended periods.  |
| Sustainability | **Medium** | Not a priority in itself, but partly a consequence of the Cost Optimisation priority. Shared resources should be used where possible and beneficial. |

## Prioritization

The benefits of the solution is relative low with regards to user visitation and business lead generation. The focus of activities should be addressing the minimum requirements of user for web sites (i.e. that it works) and reducing the workload of it's maintenance. Thus there is no room for Technical improvements for the sake of technical improvements or experimentation. 

## Recommendation

Based on the current situational statement and the business prioritization, the following problems should be addressed (in prioritized order):
* Freeing the Tech Lead from the task of setting new content to production (i.e. automating the deployment pipeline)
* Add missing capabilities in relations to the Contact Form
* Structuring the Content to enable the Content Creator to do more and allow for reusable content (i.e. reducing coupling with the public web site)