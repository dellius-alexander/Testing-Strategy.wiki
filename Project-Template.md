# Project Template
## Title: Comprehensive Testing Strategy

### Author: Jereka Mitchell, Rod Rodriguez, Dellius Alexander

### Repo: *[Testing-Strategy](https://github.com/dellius-alexander/Testing-Strategy)*

---

## Problem Statement: 

Our team is tasked to find a solution to increasing the code's confidence before it reaches production. We have built a limited version of the product (Web, Mobile, or both). Applying testing strategies, methodologies, and appropriate automation that our team believes will increase new product features' confidence before we reach production. We have taken into consideration testing methods that can be used by our fellow cross-functional teammates without blocking their work in the future, and wherein the Continuous integration (CI) and continuous delivery (CD) pipeline those methods would best fit.

## Proposed Approach: 

We have used Cypress (JavaScript) to conduct end-to-end testing of the web application front-end. And, we are taking an approach that will utilize it to protect the web application from bugs through testing measures that will take place before it reaches production. Cypress is a Javascript centered, end-to-end testing framework, and contains a behavior/test driven development library that provides automation testing without the need for Selenium. [[7]](https://github.com/dellius-alexander/Testing-Strategy/wiki/References)

<strong>“Continuous Integration doesn’t get rid of bugs, but it does make them dramatically easier to find and remove.”</strong> — Martin Fowler, Chief Scientist, ThoughtWorks [[5.1]](https://github.com/dellius-alexander/Testing-Strategy/wiki/References)

Our goal is to utilize continuous integration (CI) of development code and perform testing on the application’s workflow from beginning to end.  [[5.1,2]](https://github.com/dellius-alexander/Testing-Strategy/wiki/References) Using Cypress to help accomplish our goal to reduce with Cypress. Each integration can be verified by an automated build and automated tests. We are able to perform these functions without interfering with our team's work because Cypress allows the application to be visible at all times and has a free and open-source testrunner.  [[6]](https://github.com/dellius-alexander/Testing-Strategy/wiki/References)

This approach allows us to perform continuous delivery (CD) of new commits to the pipeline for testing and/or deployment. CD is an automated expression of your process for getting software from version control right through to your users and customers. Every change to our software (committed in source control) goes through a complex process on its way to being released. This process involves building the software in a reliable and repeatable manner, as well as progressing the built software (called a "build") through multiple stages of testing (e.g., manual, automated, and load testing) and finally to deployment. **[[1]](https://github.com/dellius-alexander/Testing-Strategy/wiki/References)**

Our method aims to replicate real user scenarios, so that the application can be throughly tested validated for integration and maintain data integrity. Using these agile methodology, each version will move from staging, to QA, and to production within the CI/CD pipeline. Upon failures the deployment is rolled back, corrections are made and the app redeployed to the build pipeline for testing and deployement to the production environment.  **[[1]](https://github.com/dellius-alexander/Testing-Strategy/wiki/References)**

## Impacts (Contributions and Risks): 

With agile development, numerous versions will be tested and released throughout the scheduled testing period. Each version will resolve potential bugs as they are found and avoid them reaching the user(s). Both developers and users will benefit in terms of catching the big issues (developers) and having a flawless user experience (user). From a business standpoint, this will decrease conflicts in the software as well as the cost of maintenance going forward. 
Possible risks incurred for this project are the potential for bugs to reach production even after end to end testing (original problem set). The rewards for this project heavily outweigh the risks in terms of how maintenance/costs moving forward will be impacted with fewer bugs/errors.


## Tentative Project Schedule:

---

| Week | Activities  | Who's Responsible  | Man Hours  |
|---|---|---|---|
|  Week of Sep. 28 |   |   |   |
|10/01/2020  | Project Planning/Project Template  | Group  | 3 hours  |
|  Week of Oct. 05 |   |   |   |
|10/06/2020  | Project Planning/Project Template  | Group  | 2 hours  |
|10/08/2020  | Project Planning/Project Template  | Group  | 3 hours  |
| "" |   |   |   |
|  Oct. 11 | Proposal Due  |   |   |
| Week of Oct. 12  |   |   |   |
| 10/16/2020| Setup Jenkins to run on kubernetes/docker  | Dellius Alexander  | TBA  |
| 10/16/2020  | Code Analysis  | Rod Rodriguez  | 2 hours  |
| Week of Oct. 19  |   |   |   |
| 10/19/2020  | Web application updates  | Jereka Mitchell  | 3 hours  |
| 10/20/2020  | Load/Unit tests  | Rod Rodriguez and Jereka Mitchell | 3 hours  |
| 10/23/2020 | Setup Pipeline to intergrate github repo, to build and run sample tests; integrate cypress and test scripts from team | Dellius Alexander  | TBA  |
|   |   |   |   |
| Week of Oct. 26  |   |   |   |
| 10/26/2020  | Identifying changes committed and monitor their performance| Jereka Mitchell | 2 hours  |
| 10/26/2020  | Automate tests in new environment  | Rod Rodriguez  | 3 hours  |
| 10/27/2020 | Do mock presentations and work out the bugs | All Team Members | TBA  |
|     |   |   |   |
|  Oct. 30 | Mock Presentation (via Teams)  |  All Team Members |   |
| Week of Nov. 02  |   |   |   |
| 11/04/2020  |  Review feedback and make necessary changes | All Team Members  | TBA  |
| 11/06/2020  | Do mock demo  | All Team Members  | TBA  |
|   |   |   |   |
| Week of Nov. 09  |   |   |   |
| 11/10/2020  | Program Refinement  | All Team Members  | TBA  |
|   |   |   |   |
|Nov 13	| Showcase at MailChimp (via Zoom) |	All Team Members |


## Expected Progress & Outcomes: 

The expectations of the project is for there to be no bugs present in the web application and to ensure that, we would perform additional test after the initial unit and integration test that should examine the code. To deal with problems that make the web app susceptible to bugs such as different testing environments that support different packages, lack of accessibility through the web application, and overloading the production server we would check for success through the CI/CD pipeline.
        If a developer makes new versions of a software, we would use the CI/CD pipeline to automate "mid-term" testing for each new version. Following that, our "final exam" testing would center around load and acceptance testing. For load testing, our continuous delivery environment would run checks to see the amount of user load our web application can actually handle processing. And, for acceptance testing, the CD pipeline would run test to make sure the web application is always "production ready". With the automation that CI/CD provides, we are able to frequently run test that will locate and handle bugs by seeing changes that were committed and identifying their source and then the tests that run eradicates them. Essentially, as a developer makes changes to the code, we automate test for them in a different environment before the changes make it to production. 



---
## References

[See References](https://github.com/dellius-alexander/Testing-Strategy/wiki/References)
