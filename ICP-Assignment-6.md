###  Welcome to ASE ICP Assignment Wiki Page!!

Name: Vinay Santhosham

Class Id: 32

LabId: 7-2

Mail-id: vsvzw@mail.umkc.edu

Professor: Yug Yung Lee

Task for this assignment is to build a Login and Register Page using Ionic Framework.

1. Command to create ionic blank project is:

ionic start myApp blank (myApp is App Name)

2. Commands to create two pages i.e, Login and Register are:

ionic g page login

ionic g page register

3. Code Snippet for Login of the Application:

` signInUser(){
    if(this.user.value == "admin" && this.password.value == "admin"){
         let alert = this.alertCtrl.create({
          title: 'Login Successful!',
          subTitle: 'You are logged in as '+this.user.value,
          buttons: ['OK']
        });
        alert.present();
    }else{
         let alert = this.alertCtrl.create({
          title: 'Login unsuccessful!',
          subTitle: 'Username or Password incorrect!!',
          buttons: ['OK']
        });
        alert.present();
    }
    console.log(this.user.value,this.password.value);`

4. Code Snippet for Register of the User:

`registerUser(){
    if(this.password.value == this.cpassword.value){
        let alert = this.alertCtrl.create({
          title: 'Registration successful!',
          subTitle: 'You are registered as '+this.user.value,
          buttons: ['OK']
        });
        alert.present();
    }else{
        let alert = this.alertCtrl.create({
          title: 'Registration unsuccessful!',
          subTitle: 'Password and Confirm password does not match',
          buttons: ['OK']
        });
        alert.present();
    }
    console.log(this.user.value,this.password.value);`

5. Run the Command "ionic serve" to run the application in browser.

6. Following screenshot is the homepage of the application.
![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%206/Documentation/home.PNG)

7. Following screenshot is the Login Page of the application.
![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%206/Documentation/login.PNG)

8. Following screenshot is the Login Page when wrong credentials are entered and Error message pops out when wrong credentials are entered.
![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%206/Documentation/incorrectLogin.PNG)

9. Following screenshot shows Login Page when correct credentials are entered with Success message.
![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%206/Documentation/correctLogin.PNG)

10.Following screenshot is the Register page of the application.
![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%206/Documentation/register.PNG)

11.Following screenshot is the Register Page when wrong password is confirmed with error message.
![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%206/Documentation/incorrectRegister.PNG)

12.Following screenshot shows Register Page when correct credentials are entered with Success message.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%206/Documentation/correctRegister.PNG)

Reference: https://ionicframework.com/docs/intro/tutorial/

