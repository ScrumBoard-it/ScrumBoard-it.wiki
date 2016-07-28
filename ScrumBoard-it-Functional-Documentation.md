# Welcome to the ScrumBoard-it Web Application !

## The application can print tickets from the bugtrackers :
* Jira
* GitHub

## Connection and configuration
### Creation of an account
Create a ScrumBoard-it account is necessary to use the application. It will allow you to configure your own utilisation of ScrumBoard-it, don't worry we don't save sensitive informations. You will just need a ***username*** and a ***password***.

### Configure ScrumBoard-it
To connect to Github, no configuration is necessary.

To connect to Jira, you have to give the parameters which own to your Jira application. You need to specify the ***Jira URL***, the ***printed tag*** (default : "Post-it") and eventually the ***complexity field's name*** and the ***businness value field's name*** (contact your systems administrator).

### Connection to a bugtracker
After login on ScrumBoard-it, choose your bugtracker application and login ***with your bugtracker login informations***. If you can't connect to Jira, make sure you entered your Jira URL correctly.

## Using ScrumBoard-it
### Choose tickets
At the home page, choose firstly the tickets's project you want to print. You can also specify the sprint (or milestone).
When you see your tickets on the lists, do a right click on tickets you want to print to add them to the printing list. Then click on ***the "Print" button***.

### Print tickets
Prepare you post-it on an A4 like displayed on the screen. Make sure you put in your printer your paper on the good direction. When everything is ready, print the internet page (it will display-off the post-it colors).
When you have printed your tickets, click on ***the "Contracted" button***, to mark the previous tickets as printed. 

## GitHub syntaxes
We have defined some specific syntaxes to allow ScrumBoard-it to interprete values and informations of a GitHub ticket. You can ignore it, but to use ScrumBoard-it maximally, we recommand to use it.

### Labels
Create this 3 labels in the repository : ***"User Story"***, ***"Subtask"***, ***"POC"*** and apply it to the tickets you want to be user stories, subtasks or proofs of concept.

Create a label ***"Printed"*** : ScrumBoard-it will add this label to the printed tickets.

### Balises
You can specify different values in your ticket, which will be save and display correctly. In the ticket description, add values under this format :
[field : value]
the fields can be :
* ***Technical complexity*** : CT (example : [CT:8] )
* ***Businness value*** : BV (example : [BV:40] )
* ***Time box*** : TB (example : [TB:16h] )

## Other specific details
### Define templates
You can choose between differents styles of impression for each ticket types. Click on the parameters button at right of the home page and define which style of post-it you prefer. ***The templates configuration will be saved in your account.***

### Change your password
You can change your password by clicking on your name at right-top, tab "Edite my profile". For safety, your old password is asked before saving a new one.

### Add and remove favorite projects
You can add a project to your favorites by clicking on the star button after selection of a project. It will appear at the top of the list.
To remove a project of your favorite list, click on your name at right-top, tab "Edite my profile" > "Favorites". Uncheck the element(s) you want to remove and save.