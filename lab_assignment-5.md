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

![register](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Register.PNG)

**b.On entering empty values in register page**

Enter empty values and click on register. User gets an alert such that username and
password cannot be empty.

![empty](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Register%20empty%20values.PNG)

**c.On entering empty password in register page:**

Entering empty password throws an error as password cannot be empty

![emptypassword](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Register%20Empty%20password.PNG)

**d.On successful registration:**

Enter valid username and password and click register. User will see a alert
showing user details are saved to database.

![success](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Register%20Successful.PNG)

**1.2. Login Page:**

Here we take values from the Mongo db which we entered in register
page and we are validating the user. If the username and password of the
user are matching, then we are allowing user to go to home page
application otherwise we are not allowing user to login to our
application by prompting an error message saying that registration was
unsuccessful.

**Screenshot of the Login Page:**

**a.Login Page**

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Successful%20login.PNG)

**b.On successful login user is redirected to home page.**

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Home%20Page.PNG)

## 2. Database

Here we are using Mongo db to store the user credentials and also to
store the drug details with its side effects. Here we are performing crud
operations in Mongo db i.e. create, retrieve, update and delete operation
in the database.

**Screenshots:**

Create a db for storing the user credentials and to store the data performed through
crud operations.

Create collections for storing side effects and user data.

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Collections%20Mongodb.PNG)

Side effects data in Mongo db:

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Side%20effects%20Mongodb.PNG)

User credentials data in Mongo db:

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Users%20list%20Mongodb.PNG)

## 3. Home page

On successful login user is redirected to home page. Home page consists
Node modules related to drugs. We are shows list of drugs in
alphabetical order. And if user search a particular drug we will display
the drug name along with side effects of the drug.

**Screenshots Home page:**

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Home%20Page.PNG)

**Drug Module:**

On click of list of drugs user will see the list of drugs in alphabetical order.

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Drug%20Node%20module.PNG)

**CRUD Operations:**

**Create:**

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Create%20%20drug%20side%20effect.PNG)

**Retrieve:**

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Reteieve%20drug.PNG)

**Delete:**

On deleting a drug user will get an alert as deleted drug from the data
base.

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Delete%20drug%201.PNG)

On click of ‘ok’ in the alert box user will get updated drug list.

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Delete%20drug%202.PNG)

**Update:**

On click of edit icon a modal popup is opened where we can update the
drug name and its side effects.

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Update%20drug.PNG)


![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Update%20drug%201.PNG)


## 4. Node Modules

Here we used a drug API to get drug details and its side effects.
Code snippet:

Screen shot:

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment5/Documentation/Drug%20Node%20module.PNG)


## References:

1. https://open.fda.gov/

2. https://www.drugbank.ca/


