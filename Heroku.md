Login to Heroku
```
heroku login
```
Everyone needs to have a Heroku account. Alexa will add you as a collaborator. At which point you can;
```
git:clone-a gapag1

bundle
```
Then 
```
heroku login
```
If you then try heroku open you should get an error which will prompt you to use a command including -a
Using the following command you should be able to heroku open
```
heroku git:remote -a gapag1
```


When you push into master on github, Heroku will automatically build and deploy.  
In branches build and deploy manually by pushing to Heroku command line and then deploying.
```
git push heroku master (only required in branches)
```

