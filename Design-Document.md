Welcome to the Writing-App wiki!
# My App Name
My App helps training the users to put their thoughts into words by putting a time limit onto how often they have to type.
​
## Audience
Teenagers/ whoever wants to practice writing.
​
## Experience
A user opens the app, he/she will enter a welcome page.
​
# Technical
## Models
CoreData, I will be using CoreDataHelper to save the documents typed.
​
## Views
UITextView, UITableView, UITableViewCells

​
## Controllers
- ViewController.swift: Main page.
- MyDocsViewController.swift: tableViewCells that stores the documents saved. It will also be where the users type their documents.
- ResultsViewController.swift: results that either show the user if he/she accomplished the task or failed.

​
## Other
Timer, CoreDataHelper, Speech to Text API (feature).
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- task 1: Make sure that UI's are working.
- task 2: Make sure that Segues are working.
- task 3: Users are able to see and work on their documents
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- task 1: Being able to set the writing session length (default: 5 minutes)
- task 2: Constraints
- task 3: Pop up warnings (continue?) if have time
​- task 4: fix bugs
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- task 1: Fix any bugs
- task 2: Launch screen storyboard
- task 3: Decorations / animations