# Week 1 Blog Entry
### February 20th - February 26th

Week one we spent developing our project proposal and plan of action. Each member contributed to the proposal and began considering what contributions we could each make to the project plan.

# Week 2 Blog Entry
### February 27th - March 5th

Week two was devoted to project research. Most members are unfamiliar with the chosen libraries for example Dash, so a lot of time was spent learning how to use these tools.

# Week 3 Blog Entry
### March 6th - March 12th

Spring break - Not a huge amount of progress but some more digging into the project plan and tech stacks.

# Week 4 Blog Entry
### March 13th - March 19th

Populated backlog of issues on Github. The first wave of issues for producing a basic dashboard application as well as some dev-ops issues such as linting was added. We also put time into learning how to produce a quality code repository, particularly with dockerizing our application. By the end of this week, we had produced the basic documents and a shell for our application including client authorization and a basic dashboard with no widgets or data.

# Week 5 Blog Entry
### March 20th - March 26th

The majority of week 5 was spent on smoothing out some of the kinks with the getting started stuff and authorization process. We successfully moved our application into docker to allow for easier and more universal use and made authorization a lot simpler by changing the redirect process from OAuth to make it more straightforward and ideally prevent users from getting a 404 error while the dashboard is booting up. Next week we will be looking into better alternatives for this process to make things even simpler for the user. We are also getting to work on some CI/CD work by attempting to add linting in the form of an Autopep8 Github action. This is still a work in progress but will hopefully be completed shortly.

# Week 6 Blog Entry
### March 27th - April 2nd

This week we started out by adding in some workflows for code factor and pytests, along with a handful of unit tests for the data manager. The data manager itself also got an update to allow for more abstract inputs and outputs using regular expressions. Once this was done, we got to work on setting up our front end a little more. We added a modal to enable users to create new widgets and select their dashboard, chart type, data type, and date range. Along with this came our first set of widgets which included the basic line and bar charts. 

# Week 7 Blog Entry
### April 3rd - April 9th

This week we have spent a lot of time refining our open-source setup. Each pull request for the repo now requires a reviewer before it can be merged. The automatic tests for these pull requests have also been updated to be slightly more restrictive. The discord server used for the project has also been updated with separate text channels for different aspects of the project. Along with this, we have also added a dashboard model to allow the user to specify their wanted name for the dashboard before adding. There have also been other features added and bug fixes, one being that a calendar now appears when selecting dates to make this process slightly quicker for the user.