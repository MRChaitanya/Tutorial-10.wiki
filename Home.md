                                                 LAB 10

Heroku App Deployment:
Step 1: Go to www.heroku.com and signup for your account and then login with your credentials
 
Step 2: Create an new app by clicking on new app. Here we have created app named ase4
 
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
 
Step 7: Now initialize the git by running the command  git init
 


Step 8: Now run the following command :
heroku git:remote -a ase4 
 

Step 9: Now by running the command add git we can add the git to the Heroku then commit the changes and push them to the heroku master.
 
Step 10:
We will get the following URL; when we first push the code to the Heroku master
https://ase4.herokuapp.com.
By navigating through the link; we can see the lab-9 Tutorial lab.
 


Thus we have deployed our application to the Heroku.


                                                                                                                                                           