Installing Ruby 2.2.2

1. first step is to install some dependencies for Ruby.

sudo apt-get update

sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev

2. sudo apt-get install libgdbm-dev libncurses5-dev automake libtool bison libffi-dev

curl -L https://get.rvm.io | bash -s stable

source /usr/local/rvm/scripts/rvm

rvm install 2.2.2

rvm use 2.2.2 --default

ruby -v

Installing Rails 4.2.3

1. gem install rails -v 4.2.3