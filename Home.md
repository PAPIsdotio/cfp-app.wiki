# Welcome to the cfp-app 

Like many other conferences and meetups, PAPIs used to rely on Google Forms & Spreadsheets to handle talk proposals. But nowadays, there’s an app for just about anything — including Calls for Proposals. Earlier this year, we opted for Ruby Central’s cfp-app, an open source Rails application that can run on Heroku and proved to be a big time saver compared to regular forms & spreadsheets. None of us knew Rails but we were still able to customize and deploy the app very quickly — here’s how.

PAPIs (the International Conference on Predictive Applications and APIs) is a community conference which features invited talks and a majority of contributed talks in 3 different tracks: technical, business, and research (see videos on Youtube and proceedings in the Journal of Machine Learning Research).

Talk proposals can be submitted by anyone and are reviewed by our program committee. We operate a “rolling acceptance” submissions policy, in which early submissions may be accepted earlier. During the whole revision process, reviewers can provide feedback for authors to improve their proposals before the CfP closes, which in the end makes a positive impact on the quality of the conference program.

The biggest academic conferences rely on complex conference management systems such as Easychair or Microsoft CMT, but for PAPIs we opted for an open source solution which is much easier to adopt. Ruby Central’s cfp-app was originally designed to run the CfPs for RailsConf and RubyConf, and they made the source code available on Github for anyone to use. Most of the features we needed were already built-in, and the fact that this app is built with Ruby on Rails makes it easy to extend its functionalities through plugins and gems.
By default, the cfp-app allows speakers to log in to the app via Twitter or Github accounts and submit their proposals through a customizable web form. Organizers create a group of reviewers who blindly review and rate proposals. Authors receive feedback from reviewers through the same platform. When decisions are made to accept/waitlist/reject proposals, authors get automatically notified by email. Moreover, the cfp-app provides slotting and scheduling tools to create the final conference program.

## Customizing the app with more sign in options

Customization is one of the key advantages of open source apps. In particular, we wanted to extend the “sign in” procedure with other providers apart from Twitter and Github. This could be easily achieved thanks to Omniauth, a library that standardizes multi-provider authentication for web apps.
Technically speaking, this change implied to include the new plugins for Google, Linkedin and Openid (omniauth-google-oauth2, omniauth-linkedin, omniauth-openid) into the ruby gemfile (Gemfile). Then, we updated the initializer with the new providers (config/initializers/omniauth.rb). Finally, we amended the “sign in” view (app/views/sessions/new.html.haml) and css file (app/assets/stylesheets/_base.css.scss) with the new providers.

## Deploying the app on Heroku

Deployment on Heroku was also time and money saving. Heroku is a cloud platform that provides infrastructure abstraction and enables fast deployment, management and scaling of apps. Moreover, Heroku offers a free tier solution called Dynos, which is ideal for prototyping apps.
Ruby Central created the cfp-app with a Github to Heroku deployment stack in mind. This allowed quicker deployment without worrying about the installation and configuration of Ruby and Postgres. It only requires to configure some app parameters, such as the App name, runtime region and configuration variables (GITHUB_KEY, GITHUB_SECRET,…).
Once the app is deployed, it can be accessed through the browser https://app-name.herokuapp.com/ and through the system console (by installing the Heroku CLI). To set up the admin user, this has to first sign in via browser and then the Heroku app owner has to set its admin flag to true from the Heroku CLI. You will find step by step instructions for deploying the cfp-app at the end of the article.
Finally, Heroku enables to schedule daily database backups through the following user interface https://postgres.heroku.com/databases/. However, the free tier solution only retains the two last backups.

## Creating a call & reviewing proposals on the app

If you are running a meetup, having only one call/event on your CfP app could be enough, but for conferences (which would get more proposals), you would create a dedicated call per conference.

![](https://cdn-images-1.medium.com/max/1600/0*iHOTGdZ0VikNMCe3.)

You can specify tags (proposal tags & reviewer tags), add custom fields, edit guidelines, and speaker notification messages… Manage roles and add reviewer and organizer accounts.

![](https://cdn-images-1.medium.com/max/1600/0*3tIPMv0hl4ld2Y35.)

Reviewers can access the list of (anonymized) proposals and sort them according to various criteria: number of reviews, standard deviation in previous reviews’ ratings, tags, etc. For any given proposal, a reviewer would provide a rating, an internal comment, and a comment to be sent to the author of the proposal (comments can actually be both ways and serve for discussions).
When enough reviews have been made, organizers can make a first pass at the list of proposals, give soft accept/waitlist/reject decisions, and when they have all agreed on decisions they can confirm them, which sends emails to authors. Authors can confirm or withdraw, and confirmed proposals can then be added to the program and schedule within the app (it even handles multiple tracks and rooms).
When we first used the app, we didn’t use its “program” and “schedule” features and chose to do this part outside of the app. It made adoption quicker for us, but now that we are more familiar with the app, we’re ready to use all its features in order to make collaboration on creating the conference program even easier and more efficient!

## Step by step deployment on Heroku

1. Fork the cfp-app repository from Ruby Central.

2. Click on “Deploy to Heroku” link at your own repository (https://github.com/your-github-account/cfp-app#deployment-on-heroku).

3. Fill in the form (App Name, Runtime Selection) on Heroku.

![](https://cdn-images-1.medium.com/max/1600/0*kW4T0JD8DyPgOMKq.)

4. Register the CfP app at Github and Twitter to obtain the application key and secret.

5. Set up the configuration variables on Heroku accordingly.

![](https://cdn-images-1.medium.com/max/1600/1*qHN2KML3ZAhiqJuctRXi-Q.png)

6. Deploy the app. The first deployment, Heroku will request profile information such as credit card, although nothing will be charged as long as you use Dynos.

![](https://cdn-images-1.medium.com/max/1600/0*UmkQ-7B-H2GC4Osb.)

7. View the app on the web browser.

8. Sign in to the CfP app with your Twitter/Github account.

![](https://cdn-images-1.medium.com/max/1600/0*M5A7g92_pEVsGlr8.)

To set up the admin user from your local’s computer console:

9. Clone locally the forked repository.

`git clone https://github.com/your-github-account/cfp-app.git`

10. Install the proposed ruby version (rvm is the ruby version manager).

`rvm install ruby-2.3.0`

11. Run locally the app through the Heroku CLI.

`heroku run console — app papis-cfp`

12. Set the first user as admin.

`p = Person.first`

`p.admin = true`

`p.save`

# Running Cfp- App locally

To setup this application locally we need to first create the required environment on the local system. To run this application locally we need to first install the ruby on rails on our system.We on install ruby on rails on windows but using Ubuntu as a base operating system is highly recommended. 
Now if you don't want to install Ubuntu on your system separately you can use a virtual machine to do it parallelly with your current operating system.

## Installing Virtual Machine and Ubuntu on your system
There are many virtual machines available online but [Virtual Box](https://www.virtualbox.org/) is an easy to install and open source virtual machine.

First, download and install the Virtual Box from this link https://www.virtualbox.org/
Then download a Ubuntu iso file - https://www.ubuntu.com/download/desktop

Go to new option in the virtual box and then follow the steps from this video https://www.youtube.com/watch?v=uXZHPGx4dDk&t=208s to install the Ubuntu on Virtual Machine 

## Installing rvm, Ruby, Rails and Postgres 
After installing virtual box and running Ubuntu on virtual box Ruby and Rails needed to install

To install Ruby on Rails first we have to install rvm and using curl. To install rvm use this command `\curl -sSL https://get.rvm.io | bash` 
 
Using rvm install ruby and rails on the system (make sure the installed ruby version is same as in the gem file) of cfp 2.2.3 if not change the version in the gem file. to install Ruby, Rails and dependencies please refer to this link http://railsapps.github.io/installrubyonrails-ubuntu.html

After installing the ruby and rails install Postgres database - https://help.ubuntu.com/community/Pos...
import the cfp app using git clone command 
(first, install git if not installed - https://www.digitalocean.com/communit...) –

After cloning file to local system run cd cfp-app command run the following command
`bundle install`

NOTE: You may need to install Qt/qmake to get Capybara to work you will get the install command in suggestions.

Create and migrate database using 
`bundle exec rake db:create db:migrate db:seed`

there could be errors try to alter the superuser 

In end run rails s command to run app locally 
( you can also refer to this video to see how to run app locally https://www.youtube.com/watch?v=ysQxu7x8I3o&t=281s )