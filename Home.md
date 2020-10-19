# Section 1: Summary

## Name of application: Tazkr (task manager)
## Description: 
This will be a task manager program that will utilize Kanban board layout as well as a timeline baked into it, in order to keep the user visually organized on what the current tasks at hand are as well as time oriented keeping the user on track with deadlines set.

This is a project we created initially for the Python stack. In that project, we got the project to a proof of concept stage. In this project, we want to make an actual fully functional app, hosted in the cloud, that we can actually use, and use for interview demo purposes.


## Who is the application for?
This application is for groups and individuals who want to keep an organized structure of their project workflow and allow for easy and relevant collaboration and task management.

## How will it help them?
It will help them by allowing them to visually map out tasks and subtasks that need to be accomplished. As well as assigning tasks to different members of the team. The application will be able to connect with the user's calendar to keep them up to date with reminders and push notifications. 

# What are the 3 main (most important) features of your application?
* Login and Registration
* A live shared board between users
* Assigning tasks

# Section 2: Wireframes
See the [initial prototype](http://tazkr-1242189523.us-east-2.elb.amazonaws.com/) here for design

# Section 3: Feature List
* Login and registration
    * Basic auth - P0
    * Oauth -- google, facebook - P0
* User profiles showing the boards they are a part of (?) - P0
* Show amount of completed tasks per board - P0
* Users able to create boards - P0
* Other users able to join board - P0
* Able to add lists to map out the production workflow - P0
* Able to add task to lists and move tasks between lists - P0
* Drag and drop - P0
* Able to create sub-tasks dependant on other tasks - P2
* See historical views of boards - P1
* Able to flag tasks to categorize them by priority - P1
* Deadlines for tasks(?) - P1
* Tags for type of task (bugfix/feature) - P1
* Able to filter or sort lists by tag/flag - P2
* Push notifications (email, text, others?) - P2
* Live Chat - P3
* See if users are online,busy,away,offline - P3
* Able to create multiple channels - P3
* Data analytics (graphs or charts) for productivity - P2
* Able to complete lists and remove them from the board - P0
* Able to delete tasks from lists - P0
* Able to edit tasks - P1
* Different project view modes, board, calender, timeline, analytics - P3
* Assign tasks to specific users(?) - P1
* Each user has a calendar to keep track of their tasks across multiple boards - P3
* Able to reassign tasks to a different user - P2
* Permissions for board - P2
* Permission level 0 - no access to the board
* Permission level 1 - can only view the board
* Permission level 2 - can add tasks but they must be reviewed and accepted by board owner before taking effect
* Permission level 3 - can add and remove tasks freely
* Permission level 4 - has complete control over the board and can add/remove users from board
* Mobile friendly interface - P2

# Section 4: Technical Considerations
## Stack components
* React (frontend)
* ASP.Net Core (server)
* Database (SQLAzure)
* Azure Webapp hosting

# Section 5: Work Distribution


