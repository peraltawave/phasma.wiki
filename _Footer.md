Project Phasma // NOV 2018

HEROKU QUESTIONS ANSWERED

How to configure database ?- The best way seems to be to use heroku postgres, it is a managed mysql database service provided by heroku, it is essentially an add on to heroku that has an option in the settngs to bring over your mysql.



mysql on heroku?- open the heroku app listings and go to the ADD-ONS SEARCH FIELD, type ClearDb MySQL, click the free option and then click provision. Now still on heroku , go to app listings, choose the app, click on settings, and that should take you to a config tab. Click reveal config vars and copy ClearDB_Database_URL

Npm install on heroku?- run nm install in the local app directory, this will install dependencies declared in the package.json file. Then you start the app locally using heroku local command, the app should be running on http://localhost:5000/. 


deploy on heroku?- usually heroku deployments can be done through git. You can also deploy by github, make a deploy to heroku button, or using war deployment. Github integration can be done through the deploy tab of apps in heroku dashboard, an authentication question should be asked through github, the first time you do this, but it should not ask for authentication after it is done once.  


heroku folder permissions?- this one was a little tricky when researching, all I found that seemed trustworthy is that you need to install composer.json in order to change folder permissions on heroku.










