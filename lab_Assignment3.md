# Lab Assignment 3

Team : The Mavericks

Team-Id: 7-1

## Contributors:

Vineeth reddy, kottam - 15 

Bhavesh, Polareddy - 28

GitHub Link: https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/tree/master/CS5551_The-Maverics_labassignment3

**Tasks to be performed in this Assignment are:**

> 1. Register User
> 2. Login User
> 3. Login User by Facebook
> 4. Using Firebase
> 5. Machine learning API (Google vision API)

### 1. Registration:

We are storing credentials and personal details of the user with the help of google Firebase. We are also validating the user input by importing ‘java.util.regex.Pattern’ package in our java file.

Screenshot:

![register](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/registerpage.jpg)


### Validating Input in 3 ways:

> 1.	Checking for empty fields
> 2.	Validating E-Mail
> 3.	Validating Password and confirm Password

**1.Cheking for empty fields:**

If the fields in the register page are not entered, then the page will throw some error saying that “All fields must entered”.

**Source code for checking Empty Fields:**

`if(unme.isEmpty() ||  pwrd.isEmpty() || cfpwrd.isEmpty()){`
                 `msgr.setText ("All fields must entered");`
                 `msgr.setVisibility(View.VISIBLE);`
             `}`

### Screenshot:

![empty register](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/empty%20fields.jpg)

### 2.Validating E-Mail:

Here we are validating whether the user entered Valid email or not by comparing the user entered email to pattern present in the regular expression package. If the user entered invalid email it will show notify by saying “Invalid Email Format”.

**Source Code:**

`else if(!Pattern.matches(emailpattern, usernme)){`
                 `messagerr.setText("Invalid email format");`
                 `messagerr.setVisibility(View.VISIBLE);`
             `}`

**Screenshot:**

![invalid email](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/invalidemail.jpg)

### 3.Validating password and confirm password:

Here we will check whether the user entered Password and Confirm Password is matching or not. If not, the application will throw an error by stating that “Password and Confirm Password must be equal”

**Source code:**

`else if(!passwd.equals(cnfpwd)){`
                 `messagerr.setText("Password and Confirm Password must be equal");`
                 `messagerr.setVisibility(View.VISIBLE);`
             `}`

**Screenshot:**

![confirmpassword](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/confirmpassword.jpg)

If the user Entered everything correct i.e., the user entered all fields, he entered valid email and he entered password and confirm password same then the user details will be stored in google firebase and notify that Registration Successful.

**Source Code:**

`else{
                 firebaseAuth.createUserWithEmailAndPassword(usernme,passwd).addOnCompleteListener(RegisterActivity.this,
                         new OnCompleteListener<AuthResult>() {
                     @Override
                     public void onComplete(@NonNull Task<AuthResult> task) {
                   if(task.isSuccessful()){
                       Toast.makeText(RegisterActivity.this, "Registered Successfully", Toast.LENGTH_SHORT).show();
                       }
                       else{
                       System.out.println(task.getException().getMessage());
                       Toast.makeText(RegisterActivity.this,
                               "Reg unsuccessful: " + task.getException().getMessage(), //ADD THIS
                               Toast.LENGTH_SHORT).show();
                       messagerr.setText(task.getException().getMessage());
                       messagerr.setVisibility(View.VISIBLE);
                   }
                     }`

**Screenshot**

![regissuccess](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/registrationsuccess.jpg)

### 2. Login

For logging in, we are using Firebase to retrieve username and password. If the username and password matches, then the user will be redirected to home page of our application.

**For using Firebase, we are importing below mentioned packages:**

`import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;`

We are making validations in login page as well. The validations in username and password are:

> 1.Empty fields
> 2.Entering Invalid E-Mail

1.Empty fields:

If the user forgot to enter username or password the application will throw an error by saying that “Username or Password cannot be empty”

**Source Code:**

`  if (usernamelgn.isEmpty() || passwordlgn.isEmpty() ) {
                    lgnerrmsg.setText("Username or Password cannot be empty");
                    lgnerrmsg.setVisibility(View.VISIBLE);
                    // return;
                }`

**Screenshot:**

![emptylogin](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/emptylogin.jpg)

### 2.Entering Incorrect E-Mail

Here we are validating whether the user entered valid email or not by comparing the input with the regular expression of email. If the pattern doesn’t match, then the application will notify the user by saying that “Invalid E-Mail Format”

**Screenshot:**

![emptylogin](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/emptylogin.jpg)

### Successful Logging-in:

When the username and password of the user matches the user will be redirected to the home page of our application.

**Source Code:**

`else{`
`firebaseAuth.signInWithEmailAndPassword(usrnmlgn,pswdlgn).addOnCompleteListener(LoginActivity.this, new OnCompleteListener<AuthResult>() {`
                        `@Override`
                        `public void onComplete(@NonNull Task<AuthResult> task) {`
                            `if(task.isSuccessful()){`
                                `Toast.makeText(LoginActivity.this, "Login Successfully", Toast.LENGTH_SHORT).show();`
                                `startActivity(new Intent(LoginActivity.this, HomeActivity.class));`
                            `}`
                            `else {`
                                `Toast.makeText(LoginActivity.this, "Login Failed", Toast.LENGTH_SHORT).show();`
                            `}`

**Screenshot:**

![valid login](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/validlogin.jpg)

### 3.Login through Facebook

We are using Facebook logging in to our application so that user can login to our application without registering as a new user.

For using Facebook login, we have to import the below mentioned packages to our java code:

`import com.facebook.CallbackManager;`
`import com.facebook.FacebookCallback;`
`import com.facebook.FacebookException;`
`import com.facebook.FacebookSdk;`
`import com.facebook.login.LoginResult;`
`import com.facebook.login.widget.LoginButton;`

**Screenshot:**

![facebooklogin](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/facebooklogin.jpg)

### 4.Using Firebase

We are using Firebase to store data entered by the user in register page and we will get that data in login page to validate user to use our web application

Some of the packages to be imported to use firebase are:

`import com.google.android.gms.tasks.OnCompleteListener;`
`import com.google.android.gms.tasks.Task;`
`import com.google.firebase.auth.AuthResult;`
`import com.google.firebase.auth.FirebaseAuth;`

**Screenshot:**

![firebase](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/firebasedashboard.png)

### 5.Using Machine learning API

We are using Google Vision API; the use of the API is that it will take image from the user either saved image or it will open camera and ask user to take picture on android device.
The main functionality of the API is that it will recognize the text in the image and it will display on the android device. Its functionality is like Google Goggles.

` @Override`
    `protected void onCreate(Bundle savedInstanceState) {`
        `super.onCreate(savedInstanceState);`
        `setContentView(R.layout.activity_main);`
        `logout=(Button)findViewById(R.id.btn_logout);`
        `surfaceView = (SurfaceView)findViewById(R.id.surfaceview);`
        `textView = (TextView)findViewById(R.id.textview);`
        `TextRecognizer textRecognizer = new TextRecognizer.Builder(getApplicationContext()).build();`
        `logout.setOnClickListener(new View.OnClickListener() {`
            `@Override`
            `public void onClick(View view) {`
                `LoginManager.getInstance().logOut();`
                `startActivity(new Intent(MainActivity.this, LoginActivity.class));`
            `}`
        `});`
        `if(!textRecognizer.isOperational()){`
            `Toast.makeText(this, "Not Available", Toast.LENGTH_SHORT).show();`
        `}`
        `else{`
            `cameraSource = new CameraSource.Builder(getApplicationContext(),textRecognizer)`
                    `.setFacing(CameraSource.CAMERA_FACING_BACK)`
                    `.setAutoFocusEnabled(true)`
                    `.build();`
            `surfaceView.getHolder().addCallback(new SurfaceHolder.Callback() {`
                `@Override`
                `public void surfaceCreated(SurfaceHolder surfaceHolder) {`
                    `try {`
                        `//ignore this`
                        `cameraSource.start(surfaceView.getHolder());`
                    `}`
                    `catch (IOException e){`
                        `e.printStackTrace();`
                    `}`
                `}`
                `@Override`
                `public void surfaceChanged(SurfaceHolder surfaceHolder, int i, int i1, int i2) {`
                `}`
                `@Override`
                `public void surfaceDestroyed(SurfaceHolder surfaceHolder) {`
                    `cameraSource.stop();`
                `}`
            `});`
        `}`
        `textRecognizer.setProcessor(new Detector.Processor<TextBlock>() {`
            `@Override`
            `public void release() {`
            `}`
            `@Override`
            `public void receiveDetections(Detector.Detections<TextBlock> detections) {`
                `final SparseArray<TextBlock> items = detections.getDetectedItems();`
                `if(items.size() != 0){`
                    `textView.post(new Runnable() {`
                        `@Override`
                        `public void run() {`
                            `StringBuilder stringBuilder = new StringBuilder();`
                            `for(int i = 0; i < items.size(); i++){`
                                `TextBlock item = items.valueAt(i);`
                                `stringBuilder.append(item.getValue());`
                                `stringBuilder.append("\n");`
                            `}`
                            `textView.setText(stringBuilder.toString());`
                        `}`
                    `});`

### Example-1:

![example1](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/example1.jpg)

### Example-2:

![example2](https://github.com/sunnyvineethreddy/CS5551_The-Maverics_labassignments/blob/master/CS5551_The-Maverics_labassignment3/Documentation/example2.jpg)

## References:

[1]. https://cloud.google.com/vision/

[2]. https://www.youtube.com/watch?v=CLjzLiU_GpE

[3]. https://youtu.be/QETnC6SEwa0

