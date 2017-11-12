SDS - Documetns

# SDS - Software Design Specification

## Introduction Document Goals

### Main Product Features & Capabilities

### Design Main Goals: 
- User friendly - The app would be easy to use and intuitive, even for young cooker.
- Flexible code - The Code is organised such is that it's easy to manipulate it later and it's simple enough to add features as needed.
- Automatic updates - Built in the system settings.
- Collaboration between users - sharing recipes and categories between users

### Main Product Features & Capabilities:

|Num|Requirements|Kind|Degree|
|:---:|:---:|:---:|:---:|
|1| Create/Delete/Edit category | functional | 1 |
|2| Create/Delete/Edit recipe | functional | 1 |
|3| Search recipe | functional | 1 |
|4| Implement Read/Voice action | functional | 1 |
|5| Select the reading rate | Performance | 2 |
|6| Upload image per recipe | functional | 2 |
|7| Choose voice | functional | 2 |
|8| Choose language | functional | 2 |
|9| Sharing recipe to user application | functional | 2 |
|10| Data backup | Securing | 2 |
|11| Sharing a recipe on an external network | functional | 3 |
|12| Buying a recipe | functional | 3 |

## Related Documentation

 * [Risk Management]
 * [User Manual]


## UML Diagrams
### Deployment Diagrams
user logs in through browser or mobile-browser to server and server connected to data base 
Our DB & Login will be provided by "MySQL DB"

<img src="https://github.com/shoamco/Smart-School-reshit/blob/master/Wiki/deployment%20diagram.png">


# or...
The following diagram contains the physical components that are used in the application and the type of interfaces between them.
* The user anyone.
* The browser is for the user (to use the application).
* The client side is implemented by angular 2.
* The server side is implemented by json.
* The DB contains the code, SQL tables and any new project or comment, added by the users.
<img src="https://github.com/sarabuc/SayCookBook/blob/master/deploymentdiagram2.jpg">


## Class Diagrams

### Note: 
All classes will include <br/>
      1. id and version columns.<br/>
      2. Getters, Setters and Cunstructures
<br/><br/>


<img src="https://github.com/sarabuc/SayCookBook/blob/master/classDiagram.png">

## Behaviour : [Sequence and/or State Diagrams]

## Persistence

## Nonfunctional requirement

|  -  | **Requirement** | **Description** |
| --- | --- | ---|
|1|Accessibility|Easy and simple to use design for a better user experience.|
|2|Responsiveness|Update DB only by user request and save favorites|
|3|Compatibility|Supporting as many browsers from different platforms.|
|4|Documentation|Reasonable documentation with functional specifications.|
|5|Price|Free or cheap, anyone can use it.|
|6|DataBase|the system will store/update the database At the request of the user in end of action.|
|7|Backup|Ensure our database safety in case of a data loss event.|

### Security

## Initial Test Plan (optional)

## Wireframes
[Risk Management]: https://github.com/sarabuc/SayCookBook/wiki/Project-Inception#3risk-management
[Sequence and/or State Diagrams]: https://github.com/sarabuc/SayCookBook/blob/master/sequence%20diagram.pdf
[User Manual]: https://github.com/sarabuc/SayCookBook/wiki/User-manual----Help