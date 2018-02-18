**Note: to read in Hebrew in word document, in [this] link.**

[this]: https://docs.google.com/document/d/1J5Xu2xmqEnbWAJhnx5rOFG-PGUWBjkoP94ohBFVb0Ww/edit?usp=sharing

# Project name:

SayCookBook - For more information, please visit our homepage in the README file

# Team Members:

You can go to our main wiki page and read more about the team members. [Team Member]
* [Tamar Efrat]
* [Devorah]
* [Shira Segal]
* [Rachel Abu]
* [Sara Erenraich]
* [Hodaya Dahary]


# **Introduction**



## Goals

Say cookbook is an application provided to manage your own recipe book in a modern way - visual and voice manage option. 
say cookbook will run on users mobile, or any default browser.  smartphone/tablet or desktop.

avoiding phisical use of your recipe book while cooking / baking in the kitchen.
no need to go and check what is the next product / operation. say cookbook will read upload the requirement and be responsive to users demands, as re saying the specefic product, or operation. will let the user concentrate on actual kitchen activity, avoid forgetfulness  and human mistakes.

The user will be able to enter his personal recipes according to the requirements of the system, enter the list of products and the preparation of the product, he can set each recipe up to three categories according to this - will search the index
  The user will be able to choose a recipe by name or search by category.
At the user's request, the application will give it the task to perform.
  The user's requests will be a closed list of words: (Continue, Next, Next - To the next action, Repeat, Previous - Back to previous action, Again, What to repeat the last action, Components - Read the components again,)

The application will also allow the user to upload a picture of the recipe (after its successful execution ...) as well as add side notes relating to its impression of the recipe.
In addition, the application will allow the user to request a recipe adapted to a certain quantity of packets - by doubling the quantity of ingredients proportionately.

App does not support:
 -Words that are not in her vocabulary.
 -Link the product to the action when you want to know each product's actions
  For example, for the action to whip eggs, the application will not have an answer to the question of how much the add-on 
  may be in the second stage of development.

### Unfulfilled requirements -

Linking the product to the action When we asked to know each of the products related to it,
During an operation, you can ask - how much, and the answer will be quantity from the product.


### Future Activities -
Expanding the vocabulary used by the user, and adapting each additional word to a specific command.
Link the product to the action when you want to know each product's actions
For example - for whipping eggs - the application will not have an answer to the question

## Scope

The app is a digital voice book.
The application includes a LOCAL STORAGE database (for storing preferred and used recipes) with cloud backup, GUI for convenience and customer requirements.
The application is written on an ANGULAR2 basis to fit both smart and home computer devices.
The app is for housewives, cooking and baking enthusiasts, and is suitable for children who are interested in kitchen ....

## Glossary

* User - An entity that is capable of performing operations in the system.
* Ingredients - List of products to prepare a recipe.
* Preparation - A list of actions detailing the instructions for preparing the recipe using the ingredients.
* Recipe - ingredients and preparation that provide the basic information for preparing a particular dish.
* Cook-someone prepares a food.

## Overview

In this document we will describe our site project in great detail, see the Use Cases chart, the User Stories table, and write down our requirements.
And the documents related to the system are: documentation of requirements, project proposal and additional links.

# Use cases
## Actor & Stakeholer Table
| # | Name of player     | Goals |
|---|-------------------------|------------|
| 1 |  cooker|Recipe Feed |
| 2 |  | Request a recipe|
| 3 |  | Request to read the next action|
| 4 |  | Request to repeat the previous action|
| 5 |  |Receive product quantity information in the recipe |
| 6 |  | Obtain information about an operation with a particular product|
| 7 |  | Share the recipe to another user.|
| 8 |  | Delete Recipe|
| 9 |  | Upload recipe image|
| 10 |  | Changing recipe quantities|






## Main Use-case Diagram

### UML diagram
<img src="https://github.com/sarabuc/SayCookBook/blob/master/uml-SayCookBook.png">


## UC1-Request a recipe

| # |    |  |
|---|-------------------------|------------|
| 1 | Main Player|Cooker |
| 2 |Purpose  |The cook wants a recipe from the recipe pool in the app|
| 3 | Scope and level |user |
| 4 | Stakeholders and interests |Cooker - to find a recipe|
| 5 | Description | The cook performs a search according to certain criteria: * According to the products in his possession * By recipe name * By keywords|
| 6 |Trigger  |The cook goes into the system |
| 7 |  Prerequisites|The cook enters the home page and from there opens the Recipe Finding menu|
| 8 | Successful termination conditions |Displays the requested recipe |
| 9 |Termination failure conditions  |Notice that the recipe is not found |
| 10 |  A major success scenario| 1. The system displays a main screen with catalog and search option 2. Cooker enters the name of the recipe 3. The system displays adjustments 4. The cooker selects a match and a request to display the recipe 5. The recipe is displayed|
|11|Extensions (Errors)|The system can not find the recipe 3A.1. There is an error typing the name of the recipe 3A.2. There is no such recipe in the database|
|12|Alternative scenarios|2 Cooker feeds keywords or category to find recipe.|

## UC2-Request to read a recipe
| # |    | |
|---|-------------------------|------------|
| 1 | Main Player|Cooker |
| 2 |Purpose  |The cook is interested in reading the recipe and its actions|
| 3 | Scope and level |user |
| 4 | Stakeholders and interests |The cooker - to make it easier to prepare a recipe|
| 5 | Description |If the cook wants to read a recipe, he can ask the application for the following services: *Next action *The previous action *Repeat the last action *Recipe components *Instructions|
| 6 |Trigger  |The cook selects a recipe reading option|
| 7 |  Prerequisites|The cook chose a recipe or introduced a new recipe|
| 8 | Successful termination conditions |The application tells the user the requested service |
| 9 |Termination failure conditions  |After a few seconds the system will notify the cooker: "You have not received an appropriate request, you can ask for help"|
| 10 |  A major success scenario|The cook asks to start reading the ingredients. *The system plays the first component. *The cooker says "next product" to hear the next component *The system plays the following component. *Return to Section 3 until the components have been read. *Cooker says "next step" *The system reads the preparatory stage. *Return to Section 6 if the preparation has not yet been completed. *The system announces the completion of the preparation of the recipe.|
|11|Extensions (Errors)|4a The system does not accept or understand input from the user 4A.1. After a few seconds the system prompts the user to come back again 4a.2. The system gives the user help words that he can play and perform.|
|12|Alternative scenarios|3.A. The user says "again" - the system reads the last product again 3.b. The user says "previous product" - the system repeats and reads the previous component 6. a. The user says "again" - the system reread the last step 6. b. The user says "the previous step" - the system repeats and reads the previous step|

# **[User Stories]**


<br/> 

1. As a user, I need to be able to access the app through my smartphone, so it will be available to me everywhere.
2. As a user, I need to be able to view my existing recipes, with a category base division, so I can easily find a recipe.
3. As a user, I want to have an option of a favorite list of recipes, add and remove. and be able of a quick search to them, so that the more useful recipes are more readily available.
4. As a user, I need the ability to create new recipe, including products and operations, by typing or reading upload.and categories my recipe,so I can keep my personal recipes in a recipe book.
5. As a user, I need to be able to update my recipe ,so I can upgrade and fix existing recipes.
6. As a user, I need the option of "Make recipe" for a selected recipe. The application will read upload the 
   products/operations, including amounts and units.  
   * The app will respond according saved words, as "next", "back", "how much", "repeat". 
   * According defined interval.
    
    so I can pre-prepare all the products required for baking and prepare the recipe without having to look at a cookbook
7. As a user, I want to find a recipe by name so I can easily find a recipe. 
8. As a user, I want to be to have an option to share recipes with other application users, so others can view and share recipes.
9. As a user, I would like to present a recipe used for several different recipes (eg Chocolate Cream) so I can get a link to this recipe from the other recipes.
10. As a user, I would like to delete recipes so that there will not be junk recipes in the Cookbook.

# **Other / Non-functioanl Requirements**

# Requirements
## Software and hardware requirements
### Software requirements
* MySQL database
* Angular2 development 
* using audio libraries and [ng-speech-recognition]
* Payment interface -https://github.com/musale/angular2paypal by payPal
* Sharing interface,  
* Github development environment.
* Until the project is submitted, the application code will be stored in GitHub.
### Hardware requirements
* The device should support loudspeaker and audio

## General requirements, support and performance
### Code quality
* The code will be written according to the writing standard accepted by Angular2.
* Before each realization of a function, documentation of its operation will be given.
* Documentation will be written in unclear and / or critical locations in the code.
* Meaningful names for variables and functions will be given.
### Reliability
The information presented to the user and the manager will be updated according to the data in the data server. The data server will be updated as soon as the user has completed updating the information and verified by the system.
### Convenience
The user interface will be easy and convenient to use, and explanations of how to use the system will be presented.
### Performance
* The response time of the system will be very short for each user action. Even for more complex computational operations.
* The system will support unlimited number of recipes.
### Resistance to malfunctions
*  The system will allow backup of the data stored in the local database, as well as cloud backup.
*  At the beginning of each function that receives input. The input data it receives will be checked.


## [User Interface Prototype]


Application first page:

![firstPage](https://github.com/sarabuc/SayCookBook/blob/master/image%20(2).png)

Create new recipe:

![CreateRecipe](https://github.com/sarabuc/SayCookBook/blob/master/image%20(1).png)

View Recipe:

![ViewRecipe](https://github.com/sarabuc/SayCookBook/blob/master/image%20(3).png)

Read recipe upload:

![Read recipe upload](https://github.com/sarabuc/SayCookBook/blob/master/image%20(5).png)

Create Category:

![Create Category](https://github.com/sarabuc/SayCookBook/blob/master/image%20(4).png)

## [Requirements Table (optional)]
|Num|Requirements|Kind|Source|Degree|
|:---:|:---:|:---:|:---:|:---:|
|1| Choose recipe | functional |  | 1 |
|2| Create new recipe | functional |  | 1 |
|3| Delete recipe | functional |  | 1 |
|4| Edit recipe | functional |  | 2 |
|5| Sharing a recipe on an external network | functional |  | 3 |
|6| Sharing recipe to user application | functional |  | 2 |
|7| List of products | functional |  | 1 |
|8| List of calories | functional |  | 2 |
|9| Buying a recipe | functional |  | 3 |
|10| Select the reading rate | Performance |  | 2 |
|11| Create/Delete/Edit category | functional |  | 1 |
|12| Search recipe | functional |  | 1 |
|13| Choose language | functional |  | 3 |
|14| Choose voice | functional |  | 2 |


# SRS Review
| # |    |  |
|---|-------------------------|------------|
| 1 |Name of project|SayCookBook |
| 2 |Customer representatives (reviewers)|Pnina Schwartz|
| 3 |The date and place of the meeting |Correspondence via online meeting (screen sharing and emails) in 5.11.2017 |
| 4 |Participants' names| Devorah, Tamar, Sara, Racheli and Shira|

## [Our correspondence]

### Points raised in the survey
| # |    |  
|---|-------------------------|
| 1 |Is there a need to limit the amount of recipes or perhaps require payment of a certain amount|
| 2 |Allow each user access to any action or yes to require certain permissions for "dangerous"|
| 3 |The importance of the "friendliness" of the application and the user experience |
| 4 |Various search options and extended functionality|

### Table of tasks from the survey 
| # |  Topic  | Action required |Responsibly|
|---|-------------------------|------------|------------|
| 1 |Application functionality|Final decision on application performance|All group members|
| 2 |User experience|PROTOTYPE design and dispatch to customer|Devorah|

[Team Member]: https://github.com/sarabuc/SayCookBook/wiki/Team
[ng-speech-recognition]: https://www.npmjs.com/package/ng-speech-recognition
[user stories]: https://github.com/sarabuc/SayCookBook/wiki/User-Stories
[User Interface Prototype]: https://github.com/sarabuc/SayCookBook/wiki/Prototype
[Requirements Table (optional)]:https://github.com/sarabuc/SayCookBook/wiki/Requirements-Table
[Our correspondence]: https://drive.google.com/open?id=108BYpbqZUog-RUprT6unKz_A1PXLyXZf
[Tamar Efrat]: https://github.com/sarabuc/SayCookBook/wiki/Team
[Devorah]: https://github.com/devorah1/
[Shira Segal]: https://github.com/shirasegal/
[Rachel Abu]: https://github.com/racheliabbou
[Sara Erenraich]: https://github.com/sarabuc/
[Hodaya Dahary]