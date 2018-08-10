The app that we access at cfp.papis.io was deployed on Heroku. 

The [app dashboard](https://dashboard.heroku.com/apps/papis-cfp) (credentials are in our password manager) gives access to Metrics, Resources, Deployment, and Settings, which include Config Vars.

Nightly backups are enabled. You can access them via Heroku by click on the Postgres database under Resources. That will open a new tab with your Heroku Postgres datastores. Click the Durability link. That page will show you all your backups. 
