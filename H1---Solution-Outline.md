# Scope
Based on the current situational statement and the business prioritization, the following problems should be addressed (in prioritized order):
* Freeing the Tech Lead from the task of setting new content to production (i.e. automating the deployment pipeline)
* Add missing capabilities in relations to the Contact Form
* Structuring the Content to enable the Content Creator to do more and allow for reusable content (i.e. reducing coupling with the public web site)
### Out of Scope
* Database - The project will not extend the current implementation to include a Database
	* The current implementation of the CMS System do not have a Database backing the content. 
* Identity Access Management - The
	* The current implementation of the CMS and Deployment system is protected by Github and AWS Access Management.

# Automating the deployment pipeline


# Add missing capabilities


# Structure the Content
A spike looking at different options of configuring the CMS context with both templates, text-files and the JSON objects. In particular the focus as on capabilities within YAML syntax and reusable raw text objects in files. 

## YAML
In particular the focus as on capabilities within YAML syntax. Yaml has some native reference to other objects within the document, but it can only reference to content that is logically earlier in the document. It was also desirable to have a separation between the Model, View and Controller - where all should be configurable. Looking at several options this was shown to be challenging due circular references. 

Having a more configurable controller for a page - e.g. a own web-site configuration file - was rejected due to the limited value it would create initially compared to the effort it would take. To accomplish this the entire context building logic would have to be rewritten. We're tempted to copy some of the utility code from the Jira Statistics Gathering tool, but since that code is in progress, it was not deemed like a good solution (nor was duplicating functionality). The conclusion was that the context structure and logic should be as is for the time being. 

## Partials
Having the possibility to include partials within the raw markdown files would be very beneficial, but the risk of circular dependencies was high. Such dependencies would require that the content creator always have this in mind. It also made the execution of the deployment steps illogical. 

After looking at offset experience, the solution by using a file pre-processor seemed the most promising. In particular the use of M4 which is natively included in all UNIX based systems (including Mac and Linux). 

The drawback of this option is that the pre-processor script would have to be run before the changes would be detected. This is fine when deploying the solution, but makes things slightly more difficult when working with files. This should be possible to mitigate by using a separate script which listens to changes on the files that are to be pre-processed.

## Conclusion
Scope limited to add M4 Pre-processing to the repository in order to be able to insert file content into markdown files.