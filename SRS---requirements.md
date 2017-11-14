# **Introduction**

**Note: most information is done in the word document, in [this] link.**

[this]: https://docs.google.com/document/d/1J5Xu2xmqEnbWAJhnx5rOFG-PGUWBjkoP94ohBFVb0Ww/edit?usp=sharing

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

| # | Name of player     | Goals |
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

## UC2
| # | Name of player     | Goals |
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

# **[User Stories]**

# **Other / Non-functioanl Requirements**

### Environmental Requirements

### Hardware Requirements

### Additional Requirements

## [User Interface Prototype]

## [Requirements Table (optional)]

[user stories]: https://github.com/sarabuc/SayCookBook/wiki/User-Stories
[User Interface Prototype]: https://github.com/sarabuc/SayCookBook/wiki/Prototype
[Requirements Table (optional)]:https://github.com/sarabuc/SayCookBook/wiki/Requirements-Table