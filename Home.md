Welcome to the franciscorabolini-st wiki!

# MongoDB Compass - Installation Guide

## Download MongoDB Compass 

Download the latest version and install: https://www.mongodb.com/try/download/compass

## Configure Overseer repo

To be able to query our databases using the MongoDB client, first we need to configure the overseer repo.

### Pull the latest version of overseer from Github. <br><br>

Open a terminal and run the following commands:

`cd overseer`<br>
`git pull`

Open the following file "Gemfile" with a text editor `../overseer/Gemfile`

Search in the file (Cmd + F) the word "paramter".

Comment (with #) from line 78 up to 81.

``` 
# gem "parameter-store",
#   :sensortower => "parameter-store",
#   :require => "parameter_store",
#   :ref => "bbbb884"
```

Save and close the file.

### Install required packages

Open a terminal.

Make sure you your terminal is located at the overseer repo. <br>

`pwd` <br>

Run the following commands:

`gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3` <br>
`\curl -sSL https://get.rvm.io | bash` <br>

`rvm install ruby-2.6.6 --disable-binary --autolibs=read-fail` <br>
`rvm use 2.6.6` <br>
`rvm --default use 2.6.6` <br>

Install brew

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

`brew install libav`<br>
`brew install libtiff`<br>

`brew tap homebrew/cask && brew install --cask chromedriver`<br>

`gem install bundler`<br>
`bundle install`<br>


If `bundle install` fails, run `brew install webp` and then run `bundle install` again.

`gem install foreman`<br>
`brew install webp`<br>

If all the previous commands worked, the overseer repo is now configured. Close the terminal.

## Launch the local server

Open a terminal and go change the directory to the overseer repo.

`cd overseer` <br>

Run the following command to start the server:<br>

`bin/mongo-prod-forward`

**WARNING!:** Never close the terminal window with the server running because it can be misconfigured. After using the database, kill the server using Control + C.

## Connect to the databases using MongoDB Compass

Open MongoDB Compass.

Select Connect> Connect to...
`mongodb://localhost:27031`

The available ports go from `27018` to `27048`.

A description of each port, databases and collections can be found here: [Link](https://docs.google.com/spreadsheets/d/1tGarvEJQwuNTlMcbMi16TVch1EQ_pkCvZGOKULntlCk/edit?usp=sharing).

Please collaborate on that file highlighting interesting/frequently used collections.





