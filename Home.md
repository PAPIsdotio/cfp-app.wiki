Welcome to the cfp-app wiki!
This app is a platform for inviting the proposals for the conference.To setup this application locally we need to first create the required environment on the local system. To run this application locally we need to first install the ruby on rails on our system.We on install ruby on rails on windows but using Ubuntu as a base operating system is highly recommended. 
Now if you don't want to install Ubuntu on your system separately you can use a virtual machine to do it parallelly with your current operating system.

# Installing Virtual Machine and Ubuntu on your system
There are many virtual machines available online but [Virtual Box](https://www.virtualbox.org/) is an easy to install and open source virtual machine.

First, download and install the Virtual Box from this link https://www.virtualbox.org/
Then download a Ubuntu iso file - https://www.ubuntu.com/download/desktop

Go to new option in the virtual box and then follow the steps from this video https://www.youtube.com/watch?v=uXZHPGx4dDk&t=208s to install the Ubuntu on Virtual Machine 

# Installing rvm, Ruby, Rails and Postgres 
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