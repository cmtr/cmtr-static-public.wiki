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
The originating idea for merging the repositories was the use of Github Actions as a free processor to deploy any changes. This will in theory require either a some AWS resources listening for new versions or setting up a build pipeline in AWS. It is not desirable to have the AWS credentials anywhere near Github nor having any more resources running on AWS without more analysis.

We are thus back to continuing using the deployment script as before. We should however extend it a bit more in order to assure that they do not deploy any content from the development branches.

## Conclusion
* Simplify and automate the deployment script so that the content creator themselves can trigger it.
* Teach the Content Creators how to trigger it.

## Tasks
* #1
* #3
* #6

# Add missing capabilities for Contact Form

The minimum required functionality is that a email is sent to the web page administrator so they can take action. Functionality of life cycle management of the request would be nice, but with the expected amount of contact request being low, the cost benefit evaluation does not allow for it.

As the solutions should have minimum cost and maintenance, reusing know technologies AWS Serverless functions seems like a good choice. They have recently allowed for direct HTTP triggers (without AWS Gateway as intermediary) and it would be a good opportunity to use this. AWS SES or AWS SNS should thus be used to send the page administrator the email.

As this will involve more on the side of the deployment, this part of the application will not be automated in the continuous deployment pipeline.

## Conclusion

* Create a basic IaC template to set up and deploy the serverless function.
* Update the frontend JS to use the AWS Lambda function and send over payload.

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