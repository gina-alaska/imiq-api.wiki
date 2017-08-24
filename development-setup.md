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

`cd imiq-map`

Check the ruby version. 

`ruby -v` 

If you used ruby-install and chruby it should show that ruby 2.1.9 is the version being used. If you are using those tools and the version is wrong run 

`chruby 2.1.9`.

Install dependencies

`bundle`, if not installed run `gem install bundler` first.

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





