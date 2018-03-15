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

`</ion-header>
  <ion-content padding class="register">
    <form class="list" >
      <ion-item>
        <ion-label floating>Username</ion-label>
        <ion-input type="email" pattern="^(.+)@(.+)$" #regEmail></ion-input>
      </ion-item>
      <ion-item>
        <ion-label floating>Password</ion-label>
        <ion-input type="password" #regPwd></ion-input>
      </ion-item>
      <ion-item>
        <ion-label floating>Confirm Password</ion-label>
        <ion-input type="password" #regCnfPwd></ion-input>
      </ion-item>`

2. Below screen shot shows the validations used in register page, comparing
password and confirm password fields, making all the fields as mandatory etc.

`register(){
    localStorage.setItem('username',this.regemail.value);
    localStorage.setItem('password',this.regpwd.value);
    let pattern=new RegExp("")

    if(this.regemail.value == "" || this.regpwd.value == "" || this.regpwd.value == "" ){
      let alert = this.alertCtrl.create({
        title: 'Registration UnSuccesful!',
        subTitle: 'Fields cannot be empty!',
        buttons: ['OK']
      });
      alert.present();
    }
    else if(this.regpwd.value != this.regpwd.value){
      let alert = this.alertCtrl.create({
        title: 'Register UnSuccesful!',
        subTitle: 'Password and Confirm Password Must Match!',
        buttons: ['OK']
      });
      alert.present();
    }
    else{
      let alert = this.alertCtrl.create({
        title: 'Register Succesful!',
        subTitle: 'Registered Succesfully',
        buttons: ['OK']
      });
      alert.present();
    }
  }`

3. Below screen shot shows usage of local storage to store the values entered in the
registered page.

` localStorage.setItem('username',this.regemail.value);
    localStorage.setItem('password',this.regpwd.value);
    let pattern=new RegExp("")`

## Screenshot of Outputs of Register Page:

### a. Registration Page

![regispage](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/regis.jpg)

### b. Password and Confirm password doesn’t match

![passconf](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/passconf.jpg)

### c. Successful Registration

![regsuccs](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/regsucc.jpg)

## 1.2. Login Page:

Here we are retrieving values from the local storage and we are
validating the user. If the username and password of the user are
matching, then we are allowing user to user our mash up application
otherwise we are not allowing user to login to our application by
prompting an error message saying that registration was unsuccessful.

### Source Code Snippet:

1. Below screen shot shows the html part for login page which contains
username and password.

`<ion-item>
        <ion-icon name="person"></ion-icon>
        <ion-icon ios="ios-person" md="md-person"></ion-icon>
        <ion-label floating>Username</ion-label>
        <ion-input type="email" id="lgn-uname" #lgnEmail></ion-input>
      </ion-item>
      <ion-item>
        <ion-icon name="lock"></ion-icon>
        <ion-icon md="md-lock"></ion-icon>
        <ion-label floating>Password</ion-label>
        <ion-input type="password" id="lgn-pwd" #lgnPwd></ion-input>
      </ion-item>
      <ion-row>
        <ion-col class="signin-col">
          <button ion-button type="submit" block (click)="loginAccount()">Login</button>
          <button ion-button class="register-btn" block clear (click)="createAccount()">Create New Account</button>
        </ion-col>
      </ion-row>`

2. Below screen shot shows the validations for username and password fields.

` if(this.lgnemail.value == "" || this.lgnpwd.value == ""){
      let alert = this.alertCtrl.create({
        title: 'Login UnSuccesful!',
        subTitle: 'Fields cannot be empty!',
        buttons: ['OK']
      });
      alert.present();`

3. The screen shot shows how to get registered values stored in local storage.

`var loginusername = localStorage.getItem('username');
    var loginpassword = localStorage.getItem('password');`

### Screenshot of the Login Page:

### a. Output on leaving empty fields

![login](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/logunsuccempty.jpg)

### b. Output on entering invalid Credentials

![invalidlogin](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/invalidlogin.jpg)

### c. On Successful Login

![loginsuccess](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/loginsucc.jpg)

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

`getFaceAnalysis(base64Image){
    // Adding Header Fields for Kairos POST Request
    let header = new Headers();
    header.append('Content-Type','application/json');
    header.append('app_id' ,'5c47b40a');
    header.append('app_key','2ae69b733e7951a5dc84b4c6740b11ad');
    // Setting Body JSON
    let body = {'image' : base64Image, 'selector' : 'ROLL'};
    this.http.post('http://api.kairos.com/detect',body, {headers : header}).map(res => res.json()).subscribe(data =>
    {
      console.log(data);
      this.imagesArray = data.images;
      this.errorArray = data.Errors;
    }, error => {
      let alert = this.alertCtrl.create({
        title: 'Failure',
        subTitle: error,
        buttons: ['OK']
      });
      alert.present();
      console.log(error);// Error getting the data
    });`

This screen shot shows about the buttons used in home page to take the picture and
analyze the picture using Kairos API.

![analysis](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/getanalysis.jpg)

This screen shot explains about using Ionic Cordova camera plugin.

![link](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/Camera%20Plugin.PNG)


## Screenshot of output:

## a. Screenshot of the home page:

![homepage](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/homepage.jpg)

## b. Screenshot of capturing image:

![pic](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/takepic.jpg)

## c. Screenshot of Face Analysis:

![analysis](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/getanalysis.jpg)

# WATSON TEXT-TO- SPEECH API

Here we are getting details from the face recognition API. Some of them
namely are age and gender. Here we are forming a sentence and passing
as a parameter to Watson text to speech API that will generate a speech
saying the “The person is 31 years old and the gender is Male”.

## Screenshot of output:

![texttospeech](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/getanalysis.jpg)

# Testing

## Karma.conf.js:

This file should contain all the test files for which we are writing unit test cases.

In the below screen shot we are writing three test cases to check validations in
login page.

In the below screen shot we are checking whether the above test cases are
matching or not.

The below screen shot shows that the test cases are success.'

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/Karma%20Jasmine%20launcher.PNG)

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/Karma%20Jasmine%20launcher.PNG)

# Plugin

Here we are using camera plugin in our ionic application. We can add
camera plugin using command prompt.


## screenshot for using camera plugin:

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/Camera%20Plugin.PNG)

# Performance

Here we are testing the performance of the application using a chrome
extension Y-slow. It will show the performance results of each page in
our application

## Y-slow Statistics:

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/YSlow%20Statistics.png)

## Y-slow Grade:

![](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/YSlow%20Grade.png)

## Y-slow Components:

![componets](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment4/Documentation/YSlow%20Components.png)

# References

1. https://ionicframework.com/docs/native/camera/