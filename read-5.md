Before starting deployment you need: 1)Heroku account 2)Node.js installed 3)npm installed 4)heroku installed 5)be logged into heroku locally

**To start deployment:**

1-Make sure your codebase is an active repo on github
2-add heroku remote to your git remote connections --run: heroku create inside your repo directory --confirm by: git remote -v (you will see heroku remote url)
3-Add a Procfile --in your repo's root directory add a text file Procfile with no file extention --touch Procfile --Procfile tells heroku what commands to run to start your app --web: node app.js --web process tells heroku to start your app by running node app.js --web is special. it is the only process that can recieve HTTP traffic
4-Listen on correct port --on heroku you must specify which specific port to listen to --make sure the port number in your environment (.env) file is set and that you are using that port
5-Do not write to local file system in your app --use a database/api
**Now we are ready to deploy**

1-Deploying your code --deploy: git push heroku :master
2-check it out! --heroku open (opens the heroku in your browser)
 

View the heroku logs to see a stream of all events associated with your app 1)heroku logs --tail (shows your remote's logs in the command line) 2) press Control+C to stop streaming the logs

 
(( ---------------------------------------- ))