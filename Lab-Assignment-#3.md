
## Submitted by

**Member 1: Saran Akkiraju**

**Class ID: 2**

**Member 2: Harish Tata**

**Class ID: 50**

**Team 8-1**

# Objectives:

1.Database
Create MongoDB collections related to your project. For example: storing user details/results etc. 
to demonstrate create/read/update/delete operations.

2.Home page
Use custom REST services for CRUD operation in MongoDB for one of the use cases related to your project.

3.Node Module 
Use at least one useful node module related to your project.

4.User Interface: 
Application should have good UI/UX

## Technologies used:
1. Html5
2. CSS3
3. JavaScript
4. AngularJS
5. BootStrap
6. Jquery
7. MongoDB
8. Express

## APIs Used:
1. Google Maps-Place Search API

## Tools Used:
1. WebStorm
2. Zenhub

## 1. Login and Register Page:

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Login.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Login_html.PNG)

The code above has all the front end logic for the LoginPage, a text field for username and password, buttons for signin
and signup and a link for forgot password.

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/SignIn_controller_code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/SignIn_Mongo_code.PNG)

The code above has back end logic for login, where in we are taking username and password from user and fetching the same from **Mongo DB** and after evaluating the credentials, upon successful login user is prompted to home page or a message is popped up.

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Register.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Register_code.PNG)

The code above is responsible for front end logic of Signup Form, where in we have text fields for Username, Email Id, 
password, Re-confirmation of password, Security question for new password, Policies to be agreed by user,and a button for signup.

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Register_getdata_Mongo_code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Register_Mongo_code.PNG)

The code above has back end logic for Sign up form, we are fetching the details entered by user and storing them in **Mongo DB**(which has unique username and email). After some validations a user can will be signed up successfully.

## 2. Mean Stack- Home page 

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Home1.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Homepage_html.PNG)

**Google Maps-Places Search API**

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/API1.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/API2.PNG)

The code above has logic for displaying results of Google Maps-Places Search API, it displays the places with their name,address and rating of the place given by the users of the destination and with the interest searched in the homepage.
![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Home_Controller_code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Home_Controller_code2.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Home_Controller_code3.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/RestApi_Server_code.PNG)

The code above has controller logic and function call to API with Key, which then fetches all the relevant details name,address and rating of a place of a particular city.


## 3. Profile Page

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Profile.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Profile_html.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Profile_Controller_Code.PNG)

The details which are entered in profile page are stored in the data base i.e in Mongo DB of that particular user.(update operation in Mongo DB)

## 4. Contact Page
![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Contact.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Contact_html.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Contact_Controller.PNG)

The code above has details like name, email ID an Class ID.

## 5. Account Settings Page

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Account.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Account_settings.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Acoount_Controller.PNG)

If you want to delete your account , in the settings page it can be done.It removes all the details from the database.
(Delete operation in Mongo DB)

## 6. Heroku Deployment
After building your application we have to deploy the application in cloud.Is is achieved with the of Heroku. You can deploy the app in 2 ways either by command line or by gui of heroku.

Command Line
* First create an app in heroku
* Clone the repo into your local system .
* Add all the files into the repo (command- git add.)
* Commit all the files into the repo(comand - git commit -m "commit message")
* Push the master branch into heroku you will get message deployment successful when build is succeeded(git push --set-upstream repo name master)
* Open the app with the url generated by heroku.

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Heroku1.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Heroku2.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Heroku3.PNG)

HEROKU LINK :- https://lab3-team8-50-02.herokuapp.com/

GUI
* Connect your git repo to the heroku 
* Click on deploy button.
* On successful deploy click on open to view your application.

## 7.CRUD Operations code
![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Update_Mongo_code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Delete_Mongo_code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/SignIn_Mongo_code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Register_getdata_Mongo_code.PNG)

## 8.Zenhub
# **Work Collaboration** :
### **Burn-down chart for each increment**

![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/BurnDownReport.PNG)

### Issues closed in three increments
![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Issues.PNG)

4) **Contribution chart for lab assignment 1**
![](https://github.com/htata31/CS5551_TEAM8_LAB3/blob/master/Documentation/Contributions.PNG)

contribution by

**Saran** :REST service, Node Module

**Harish** : MongoDB CRUD Operations, Heroku Deployment

****YOUTUBE LINK****
https://youtu.be/YxiF2I9ARU8

## References:
https://dashboard.heroku.com

https://mlab.com/

