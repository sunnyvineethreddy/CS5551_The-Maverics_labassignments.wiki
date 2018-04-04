# Lab Assignment 5

Team : The Mavericks

Team-Id: 7-1

## Contributors:

Vineeth reddy, kottam - 15 

Bhavesh, Polareddy - 28

GitHub Link: https://github.com/sunnyvineethreddy/CS5551_The-
Maverics_labassignments/tree/master/CS5551_The-
Maverics_labassignment5

**Tasks to be performed in this Assignment are:**

**1. Login and Registration Pages:**

The application should have login page for the existing user and
the registration page for new users (You can use part of work done
in class Exercise)

**2. Database**

Create MongoDB collections related to your project. For example:
storing user details/results etc. to demonstrate create/update/delete
operations

**3. Home page**

Use custom REST services for CRUD operation in MongoDB for
one of the use cases related to your project

**4. Node Modules**

Use at least one useful node module related to your project like

**5. User Interface**

Application should have good UI/UX.


## 1. Login and Registration Pages:

**1.1. Register Page:**

We are using username and password entered by the user as an input and
storing the details in Mongo Db. Here we are validating whether the
input fields are entered or not. When user enter valid username and
password i.e. when the user name is valid and password is valid. On
success an alert message is displayed as Registration is Successful or
else it will prompt as Registration was unsuccessful

**Screenshot of outputs of Register Page:**

**a.Empty Registration Page**

Register page contains username and password fields. On entering valid values
user can register.

**b.On entering empty values in register page**

Enter empty values and click on register. User gets an alert such that username and
password cannot be empty.

**c.On entering empty password in register page:**

Entering empty password throws an error as password cannot be empty

**d.On successful registration:**

Enter valid username and password and click register. User will see a alert
showing user details are saved to database.

**1.2. Login Page:**

Here we take values from the Mongo db which we entered in register
page and we are validating the user. If the username and password of the
user are matching, then we are allowing user to go to home page
application otherwise we are not allowing user to login to our
application by prompting an error message saying that registration was
unsuccessful.

**Screenshot of the Login Page:**

**a.Login Page**

**b.On successful login user is redirected to home page.**

## 2. Database

Here we are using Mongo db to store the user credentials and also to
store the drug details with its side effects. Here we are performing crud
operations in Mongo db i.e. create, retrieve, update and delete operation
in the database.

**Screenshots:**


## 3. Home page


## 4. Node Modules


## 5. User Interface
