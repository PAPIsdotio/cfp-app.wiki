The information below applies to the app running in production on Heroku. You need to have installed the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#staying-up-to-date) on your machine.

Launch Heroku console from your machine:

```bash
heroku run console --app papis-cfp
```

In the Heroku console, enter the following commands:

```bash
u = User.find_by_email('someone@gmail.com') 
u.admin = true 
u.save 
```