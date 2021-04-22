Welcome to the franciscorabolini-st wiki!

# MongoDB Compass - Install Guide

## Download MongoDB Compass 

Download the latest version and install: https://www.mongodb.com/try/download/compass

## Configure Overseer repo

To be able to query our databases using the MongoDB client, first we need to configure the overseer repo.

1) Pull the latest version of overseer from Github. <br><br>

Open a terminal

`cd overseer`<br>
`git pull`

2) Install required packages

`gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3`
`\curl -sSL https://get.rvm.io | bash`

`rvm install ruby-2.6.6 --disable-binary --autolibs=read-fail`
`rvm use 2.6.6`
`rvm --default use 2.6.6`

Install brew

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

`brew install libav`
`brew install libtiff`

`brew tap homebrew/cask && brew install --cask chromedriver`

`gem install bundler`
`bundle install`

`gem install foreman`
`brew install webp`

If all the previous commands worked, you are 





