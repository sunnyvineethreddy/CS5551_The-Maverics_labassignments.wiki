# CS551 Advanced Software Engineering

## LAB ASSIGNMENT #4

GitHub Url: 
https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/tree/master/CS5551_The-Maverics_labassignment4

Wiki Link: https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/wiki/lab_Assignment4

> Team-ID: 7-1

> Venkata Bhavesh, Polareddy – 28

> Vineeth Reddy, Kottam – 15

## 1. Login and Registration Page

### 1.1. Register Page:

Here we are taking user name and password from the user as an input
and storing the details in Local Storage. Here we are validating whether
the password and confirm password are matching or not. When
everything works well i.e., when the user name is valid and password
and confirm password are matching. On success it will prompt as
Registration is Successful or else It will prompt as Registration was
unsuccessful

### Source Code Snippet:

1. Below screen shot clearly describes the html page in designing registration
page consisting Username, Password and Confirm Password fields.

2. Below screen shot shows the validations used in register page, comparing
password and confirm password fields, making all the fields as mandatory etc.

3. Below screen shot shows usage of local storage to store the values entered in the
registered page.

## Screenshot of Outputs of Register Page:

### a. Registration Page

### b. Password and Confirm password doesn’t match

### c. Successful Registration

## 1.2. Login Page:

Here we are retrieving values from the local storage and we are
validating the user. If the username and password of the user are
matching, then we are allowing user to user our mash up application
otherwise we are not allowing user to login to our application by
prompting an error message saying that registration was unsuccessful.

### Source Code Snippet:

1. Below screen shot shows the html part for login page which contains
username and password.

2. Below screen shot shows the validations for username and password fields.

3. The screen shot shows how to get registered values stored in local storage.

### Screenshot of the Login Page:

### a. Output on leaving empty fields

### b. Output on entering invalid Credentials

### c. On Successful Login

# Home Page

In the home page we are going to use camera plugin and store that
picture and use that picture for the mash up application

Here we are using two API’s they are:

## 1.KAIRO’S FACE RECOGNITION API

In this API we are passing image that was taken by the camera in mobile
phone. The image was passed using POST method to the KAIRO’s API.
The API will give some of the attributes about the picture that was
posted some of them are age, gender, color and give information
whether he/she is using glasses or not. But we are taking only age and
gender from the JSON file.

### Source Code Snippet:

This screen shot shows about the buttons used in home page to take the picture and
analyze the picture using Kairos API.

This screen shot is for analyzing the picture clicked and to get an error if
something is incorrect.

This screen shot explains about using Ionic Cordova camera plugin.

This screen shot explains usage of Kairos API to analyze the picture taken using
Cordova camera plugin.

## Screenshot of output:

## a. Screenshot of the home page:

## b. Screenshot of capturing image:

## c. Screenshot of Face Analysis:

# WATSON TEXT-TO- SPEECH API

Here we are getting details from the face recognition API. Some of them
namely are age and gender. Here we are forming a sentence and passing
as a parameter to Watson text to speech API that will generate a speech
saying the “The person is 31 years old and the gender is Male”.

## Screenshot of output:

# Testing

## Karma.conf.js:

This file should contain all the test files for which we are writing unit test cases.

In the below screen shot we are writing three test cases to check validations in
login page.

In the below screen shot we are checking whether the above test cases are
matching or not.

The below screen shot shows that the test cases are success.

# Plugin

Here we are using camera plugin in our ionic application. We can add
camera plugin using command prompt.

## Source code for using camera plugin:

# Performance

Here we are testing the performance of the application using a chrome
extension Y-slow. It will show the performance results of each page in
our application

## Y-slow Statistics:

## Y-slow Grade:

## Y-slow Components:

# References