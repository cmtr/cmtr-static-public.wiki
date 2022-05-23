
# Users

The following key **Users** has been identified for the Product.

| Type | User | User Summary |
| --- | --- | --- |
| Internal | Business Owner | This is the Product and Project Sponsor. The main beneficiary which also pays for the whole endeavour. |
| Internal | Content Creator | This may be the Business Owner or someone working on their behalf. They are responsible for managing the content if the site. |
| Internal | Tech Lead | This is the user which is responsible for all technical aspects of the product. This included technical solutions design, documentation, design, development and operations of the product. |
| External | Existing Client | This is a User which already have a commercial relationship with the Business.  |
| External | Prospect Client | This is a User which do not have a commercial relationship with the Business, but for which the Business Owner may want. |
| External | 3rd Party  | This is a User which have some interest in the Business or the Business Employees. |

# Scenarios

The following key Scenarios has been identified for the Product.

### Prospect Client Evaluating Company Technical Competence
The **Business Owner** is actively pursuing a commercial opportunity to provide technical advisory services to a company they have not previously worked with. The **Prospective Client** has heard the sales pitch, but have doubts whether it is just nice words, or also have substance backing them. The **Business Owner** tells the **Prospective Client** to have a look at some of the publications on their home site for more detailed examples.

### A Prospect Client is Actively Looking for Suppliers with a Desired Competency
**Positive Use Case -**  A **Prospect Client** is searching their extended network for new suppliers that can help them with their specific problem. While researching the company, they see content related to their specific problem and immediately see that there is potential opportunity for the companies to cooperate. Hence saving time and effort for both Client and Supplier.

**Negative Use Case -** A **Prospect Client** is searching their extended network for new suppliers that can help them with their specific problem. While researching the company, they see the content does _not_ relate to their specific problem and immediate write the company off as a potential supplier. Hence saving time and effort for both Client and Supplier perusing an opportunity that would not be fruitful.

# Requirements

The following details the high level Business and Stakeholder requirements to the Product. Solutions, Transition, Project and Quality Requirements will be elaborated and detailed on a Project level.

## Business Requirement
| # | As a | I want | so that | Decision | Status | Comment |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Business Owner | to be able to publicly showcase how we are, what we stand for, and why we exist|both people familiar and unfamiliar with us have an opportunity to know us | Accept | Done |Pre-existing Functionality |
| 2 | Business Owner | to detailed show case the expertise of company | existing and potential clients can feel assured that there is substance to our promises | Accepted | Done | Pre-existing Functionality |
| 3 | Business Owner | to detailed show case the expertise and experience of our employees | existing and potential clients can get a understanding of our individual consultants potential value contribution | Deferred | Not Started | |
| 4 | Business Owner | to have little to no recurring external charges for the product | I can leave it unattended and only work on it when I have spare time| Accepted | Done | Pre-existing Functionality |
| 5 | Business Owner | our public content to be reusable or useful for others | we show that we practice what we preach| Accepted | Not stated | |
|6| Business Owner | it to be easy for potential clients to contact us | we do not miss opportunities to grow the business | Accepted | Not stated | | 

## Stakeholder Requirement
| # | As a | I want | so that | Decision | Status | Comment |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Tech Lead | the solution to have minimal operational maintenance needs | I can confidently can focus my efforts on other initiatives while being assured the solution is operational| Accepted | Done | Pre-existing functionality - use of static file hosting |
| 2 | Tech Lead |the deployment of the solution to have minimal operation needs | that I can trust that the content creator can do the job without my help| Accepted | Done | Pre-existing functionality - Bash Deployment Script |
| 3 | Content Creator | the content to be reusable in many contexts | I dont have to repeat my efforts and spend considerable time managing the same content | Accepted | Done | Using Markdown |
| 4 | Content Creator | to be able to reuse stock photos, image tags and descriptions | I dont have to repeat myself| Accepted | Done | Pre-existing functionality - JSON file|
| 5 | Content Creator | to be able to define and inject graphical content using PlantUML | I can refine the content without having to re-render, update image, and know where it is used | Accepted | Not Started | |
| 6 | Content Creator | to be able to set into production content changes without the help from the Tech Lead | that the business can use the Tech Leads time at more value creating efforts | Accepted | Done | Pre-existing functionality - Bash Script | 
| 7 | Content Creator | to be able to see the effects of my changes in a safe manner before publishing | I dont inadvertently publish erroneous or bad content | Accepted | Done | Pre-existing functionality |
| 8 | Potential Client | to easily be able to contact the business | we investigate if we have a opportunity to cooperate | Accepted | Not stated | |