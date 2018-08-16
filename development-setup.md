How to set up a development environment for imiq-api. These directions should work for linux or macOS

## Contents
* [[Install ruby|https://github.com/gina-alaska/imiq-api/wiki/Development-Setup#install-ruby]]
* [[Install JDK|https://github.com/gina-alaska/imiq-api/wiki/Development-Setup#install-java]]
* [[Imiq-api setup|https://github.com/gina-alaska/imiq-api/wiki/Development-Setup#imiq-api-setup]]

## Install ruby
Install ruby 2.1.9, it is recommended that you use [[ruby-install|https://github.com/postmodern/ruby-install]] and [[chruby|https://github.com/postmodern/chruby]]. 

`ruby-install ruby 2.1.9`

`chruby 2.1.9`

Note: the repo contains a .ruby-version file. If you set up chruby's [[auto switching|https://github.com/postmodern/chruby#auto-switching]] feature ruby 2.1.9 should automatically be set as the ruby version when you cd to the imiq-api directory if ruby 2.1.9 is installed on your system.

## Install java

install the Java JDK from http://www.oracle.com/technetwork/java/javase/downloads/index.html

## Imiq-api setup

Clone [[imiq-api|https://github.com/gina-alaska/imiq-api]] 

`git clone git@github.com:gina-alaska/imiq-api.git`

Change to the the repo. 

`cd imiq-api`

Check the ruby version. 

`ruby -v` 

If you used ruby-install and chruby it should show that ruby 2.1.9 is the version being used. If you are using those tools and the version is wrong run 

`chruby 2.1.9`.

Install dependencies

`bundle`, if not installed run `gem install bundler` first.

create a .env file and put the following in it 

```
SECRET_KEY_BASE="513f80048ef46870b18575de13a211000d14a920b26ff735ff73376fbdbc6f24adeedd15b029184197bf6e607790ea72c854ec17ba3b55dd753b7e9a18dde2ee"
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
ELASTICSEARCH_HOST="localhost"
AWS_CLIENT_ID=""
AWS_CLIENT_SECRET=""
SUNSPOT_HOST="localhost"
REDIS_HOST="localhost"
# DATABASE_URL=postgresql://imiq:1c315n1c3@localhost:9111
DATABASE_URL=postgresql://imiq:1c315n1c3@imiqdb.gina.alaska.edu
DB_SCHEMA_DEVELOPMENT="tables,views"
```


set up the solr index, this will take a while

`rake sunspot:solr:start`

`rake sunspot:solr:reindex`

if the second command fails reinitialize solr by

`rake sunspot:solr:start`

`rm -r solr`

`rake sunspot:solr:start`

`rake sunspot:solr:reindex`

start the server

rails server -p 3001
*note make sure that the ports between imiq-api and imiq-map are not the same, and that the imiq-map config/secrets.yml file points the imiq-api url to the correct port.



