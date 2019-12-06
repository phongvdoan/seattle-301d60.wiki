# Heroku
## Deploy the app
* use `heroku create` 
 * a git remote of heroku will be created and associated with the local repo
* deploy code with `git push heroku master`
## Veiw Logs
* `heroku logs --tail` to view information about the app
 * `control-c` to stop running.
## Define a procfile
* a text file in the root directory to declare what commands should be executed at the start of the app.
* by default app is deplyed on a free dyno
* `heroku open` to open the deployment on a web tab
## Declare app dependencire
* package.json defines this
* can create one by running `npm init --yes`
* `npm install` to install the appropriate node version with the dependencies.
## Run the app
* `heroku local web` to run it on http://localhost:5000

