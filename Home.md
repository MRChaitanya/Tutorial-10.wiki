                                                 LAB 10

Heroku App Deployment:
Step 1: Go to www.heroku.com and signup for your account and then login with your credentials

 ![](https://github.com/MRChaitanya/Tutorial-10/blob/master/Login.PNG)

Step 2: Create an new app by clicking on new app. Here we have created app named ase4
 
![](https://github.com/MRChaitanya/Tutorial-10/blob/master/app.PNG)

Step 3: Now we have installed Heroku Cli by using the following commands:
                        npm i -g heroku

Step 4: Now add the procfile in your lab -9 tutorial with the following line of code
 web: node index.js

step 5: Add the following lines of code in package.json file
"engines": {
  "node": "12.9.0",
  "npm": "6.10.2"
}

Step 6: Now create a new repository in your git and connect it with your Heroku and open Heroku CLI and run the following commands.

![](https://github.com/MRChaitanya/Tutorial-10/blob/master/herokucli.PNG)
 
Step 7: Now initialize the git by running the command  git init
 
![](https://github.com/MRChaitanya/Tutorial-10/blob/master/gitinit.PNG)

Step 8: Now run the following command :
heroku git:remote -a ase4 
 
![](https://github.com/MRChaitanya/Tutorial-10/blob/master/herokuremote.PNG)

Step 9: Now by running the command add git we can add the git to the Heroku then commit the changes and push them to the heroku master.
 
![](https://github.com/MRChaitanya/Tutorial-10/blob/master/herokupush.PNG)

Step 10: We will get the following URL; when we first push the code to the Heroku master
https://ase4.herokuapp.com.
By navigating through the link; we can see the lab-9 Tutorial lab.
 
![](https://github.com/MRChaitanya/Tutorial-10/blob/master/lab9.PNG)

Thus we have deployed our application to the Heroku.


                                                                                                                                                           