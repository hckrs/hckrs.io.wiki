This section assumes you have already installed the **meteor** and **hckrs.io** tools, otherwise move to the [[Installation]] section first.

In order to develop hckrs.io you need to run the whole project locally on your computer. Therefore you have to start up a local server. Follow the following steps.

####Run local development server
1. Open a Terminal an navigate to the project folder, e.g.  
`cd ~/my-projects/hckrs.io-development/`
2. Go into the *web* folder by entering `cd web`
3. Start up a local server by entering the command
`hckrs run`
4. Wait, meteor will start up a server. 
5. After a few seconds the Terminal displays the URL from where you can access the site, e.g. 
`http://10.0.0.2.xip.io:3000`
Copy this URL to your browser's address bar.

####Login at the site
Now meteor is running and you have opened the local site in your browser you will hopefully see a working copy of hckrs.io.  
In order to signup/login **YOU HAVE TO USE TWITTER**, because *Facebook* and *Github* don't work locally. In the case you really want to use the Facebook or Github login, you must make sure your local IP address is 10.0.0.2.  

####Start coding
Now you are ready to start coding. Developing a [meteor](http://www.meteor.com) application is great, because each time you edit code, the browser will automatically refresh the page. Happy coding :)

####What's next?
To get a better understanding of how the project is organised, you will probably read the [[Project Structure]] section.