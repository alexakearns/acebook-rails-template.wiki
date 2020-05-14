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
## Error After Updating Database
When you update the database schema and then try to heroku open, it is likely that you will get the following in your browser;
```
We're sorry, but something went wrong.
If you are the application owner check the logs for more information.
```
Run on the command line:
```
heroku run rails db:migrate
```
https://stackoverflow.com/questions/7669077/heroku-deployment-dead-pages-were-sorry-but-something-went-wrong

