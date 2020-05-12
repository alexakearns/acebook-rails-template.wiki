To deploy on travis we added:

In config/application.rb
```
require 'uri'
```
In travis.yml

```
language: ruby
services:
- postgresql
rvm:
- 2.5.0
install:
- gem uninstall bundler
- gem install bundler --version '1.7.4'
- bundle install
- rails db:create
- rails db:migrate
script: rake
deploy:
  skip_cleanup: true
  provider: heroku
  api_key:
    secure: SECURE_API_KEY
  app: gapag1
```
The provider tells you which site you are deploying on and app is simply the name we gave our app on Heroku, not the name of the app on github.

To generate the secure_api_key go on your Heroku account and find you API key
Use the following command;

```
travis encrypt paste-API-key-here --add deploy.api_key --pro
```
This generates the secure API key and adds it to your travis.yml
It may prompt you to do the command 
```
travis login --pro
```
Which allows you to connect to your github account.

You may also need to;

```
brew install travis
```

##Useful links
Links for setup and bug fixing.
- https://medium.com/@felipeluizsoares/automatically-deploy-with-travis-ci-and-heroku-ddba1361647f
- https://stackoverflow.com/questions/51925918/issues-with-deploying-to-heroku-via-travis-ci