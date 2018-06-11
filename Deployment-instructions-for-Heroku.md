# Deployment instructions for Heroku 
The current CiviWiki application is setup to run on [Heroku](https://www.heroku.com/).

You can easily deploy your own version up to the cloud by following these steps:

### 1. Clone or Fork the CiviWiki repository
### 2. Complete the local [setup instructions](https://github.com/CiviWiki/OpenCiviWiki/blob/dev/CONTRIBUTING.md#set-up-instructions)
### 3. Create a new app via the Heroku Dashboard with the following specs:

Buildpack: 
* heroku/python

Required Add-ons:
* [Heroku Postgres](https://elements.heroku.com/addons/heroku-postgresql)
* [Heroku Redis](https://elements.heroku.com/addons/heroku-redis)

### 3. Set the necessary [environment variables](https://github.com/CiviWiki/OpenCiviWiki/blob/dev/CONTRIBUTING.md#environment-variables)
NOTE: The environment variable `DEBUG` must be set to `True` to set the corresponding Django debug mode.

### 4. Connect your local app to Heroku, by either using the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) to [deploy with git](https://devcenter.heroku.com/articles/git) or the Github Integration feature in the dashboard.

### 5. If needed, run the migration command on the Heroku app using the Heroku CLI
`python manage.py runmigrations`
