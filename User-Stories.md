# User Stories
***
 ## Citizens
* Story: As a citizen, I want to be able to propose projects of change in the local community(park renovation, more shops, disability access etc.) so that we can improve the general quality of life.
* Details: Form function which posts to a list feed of current proposed projects
* Tests:
Mock project will be created by user one
User two will view new project in feed
Admin account will view project
___
* Story: As a citizen, I want to be able to click and vote for suggestions already made, so that a decision can be made on what changes should take place.
* Details: Yes or no button
* Tests:
A project will be created by user one
User two will vote yes
User three will vote no
___
* Story: As a citizen, I want to be able to give further suggestions, via a thread, to projects that are trending, so that the idea can be scoped out as much as possible.
* Details: This will be in the form of a comments section that can then be ‘liked’
* Tests:
A project will be created by user one
User two will add a comment
User three will like user two’s comment
___
* Story: As a citizen, I want to be able to login with a unique id.
* Details: Login page. Email validation. Password etc. ID-phone no. Unique identifier
* Tests:
Account will be created by user one
Account will be created by user two
User three will try to login to user one’s account
___
* Story: As a citizen, I want to be able to search via a search bar, for trending projects by area and type to see what projects I can vote for.
* Details: Search function and project list page. 
* Tests:
We will create ten mock user projects for this test
User one will search for project categories
User two will search for projects based on location/catchment area
User three will search for projects outside their given catchment area
___
* Story: As a citizen, I want to be able to see the budget remaining for the specified time period(quarter, year etc.) in the form of a graph/pie chart etc.
* Details: Tab/page which provides a top line overview of what projects have been completed, what projects are in progress and the remaining budget for the quarter. 
* Test:
Ten mock projects will be created and assigned to different stages in development (complete/in progress etc)
User will view all aspects of the completed project section
User will view all aspects of the in progress section
___
* Story: As a citizen, I want to be able to view projects that are being funded so far, so I can watch local progress.
* Details: Perhaps a pretty timeline - not dissimilar to a kickstarter fund bar with time markers on it, pictures and progress.
* Tests:
One mock project will be created and documented
User one will view all aspects of the timeline and documentation of the project
___
* Story: As a citizen, I want to be able to click and flag other citizens that are being unhelpful,, abusive or rude, so that action can be taken against them.
* Details: Similar to facebook’s report/flag!. If a user has been flagged once, they will receive an automated, in-app message. If a user has been flagged twice, they will no longer be able to put forward project ideas or comments. If a user has been reported, admin will receive automated notification and they will be able to review the user’s comment/project privileges.
* Tests:
A project will be created by user one
User two will comment
User three will flag both user two’s comments
User four will report user one’s project
Admin will check for automated notification
User three will flag user two’s comments
___
* Story: As a citizen, I want to be able to see a feed of projects that might interest me within the local area that I could vote for.
* Details: This will be in the form of a dashboard, the search function can take place on this page
* Tests:
Fifty shell projects will be created
Three user accounts will be created
All users will view their dashboard
___
* Story: As a citizen, I want a government administrator to upload a budget forecast and timelines for implementation for a particular project, that will then be able to view.
* Details: Once 25% of the population have voted yes for a project, admin will be sent an email with the initial project outline and comments. They will then work on forecasting a budget. NB. Look at the current petition laws for assessing how many votes it takes before an idea/project is taken seriously.
* Tests:
A project will be created by user one
All users will vote on the project
At the 40% marker government official will draw up an estimated budget and timeline for implementation
___
* Story: As a citizen, I want to receive an optional notification of budget updates for current spend and current credit. 
* Details: Perhaps by way of a text alert or application notification. Users will also receive updates as key projected milestones are passed. Users can turn this off and on in the settings.
* Tests:
We will simulate budget spend and alerts
User one will then turn off the notification settings
___
* Story: As a citizen, I want to receive alerts that let me know when there is something to vote on in my area. 
* Details: Perhaps by way of a text alert or application notification. Users can turn notifications off and on. 
* Tests: 
We will simulate the sending of an alert
User will click on the alert and be returned to the application 
User will vote on the project
User will then turn off and on the notification settings
___
* Story: As a citizen, I want to have an influence over both the localities where I live and where I work. 
* Details: Perhaps a multiplier based on location details. 
* Tests: ...
___
## Government Administrator
 
* Story: As a government administrator, I want to view initial trending projects and suggestions that have been made by the public via a catchment area based feed.
* Details: Statistical breakdown of the types of projects that are being most often suggested, approved and voted for in their constituents’ area
* Tests:
Five user accounts will be created
Five projects will be created in and outside of catchment area.
We will simulate votes on those projects and create statistical feedback in graphs etc. 
 ___
* Story: As a government administrator, I want to be able to enter budget and concise project plan via form, so that users can view this.
* Details: This will be a cms created for admin use only.
* Test:
A project will be created by user one
Admin one will enter budget details and submit
User one will view approved budget
 ___
* Story: As a governmental administrator, I want to be able to terminate a trending project, if it is no longer feasible(due to legal reasons etc.).
* Details: This will show on the projects page and will visually indicate to the user that the project has been cancelled and provide an appropriate reason.
* Test:
We will simulate the creation of a ‘bad’ project
Administrator one will terminate a trending project and provide an explanation for the termination
___
* Story: As a governmental administrator, I want to be able to see the budget remaining for the specified time period(quarter, year etc.).
* Details: Detailed timeline provided by the initial forecaster, with step by step accounts and feedback from the ‘project manager’. 
* Test:
A project space will be created on the administrative platform
The government project manager will then update the project profile with an accounting of the timeline, budget, spend, delays etc.
We will simulate this profile and it’s updates
___
* Story: As a governmental administrator, I want to be able to view projects that are being/ have been funded so far, so I can watch local progress.
* Details: This will be similar to the user’s dashboard whereby they can view projects that have been funded. However, the admin will be able to update the project progress timeline. They will be able to create milestones and upload pictures and information.
* Tests:
A project will be created by user one
Simulate 40% voting benchmark
Admin will add estimated budget and plan of project
Simulate 60% voting benchmark
Admin will click to confirm project okayed
Admin will complete milestones(pictures, comments)
___
* Story: As a governmental administrator, I want to be able to flag projects that a budget has been drawn for to other administrators.
* Details: Notification for administrators which alerts them to project updates
* Tests: Administrator will click to notify other admins when budget/project outlines have been drawn and approved.
___
* Story: As a governmental administrator, I want to be able to okay a project if a 60% vote benchmark has been reached.
* Details: Administrator will receive notification once their budgeted project has been okayed and they will be able to accept project.
* Tests:
A project will be created by user one
Votes will be simulated up to 40%
Admin will draw a budget
Votes will be simulated up to 60%
Admin will okay the project
User one will view project timeline
