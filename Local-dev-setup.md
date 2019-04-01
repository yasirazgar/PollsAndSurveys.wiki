Install rvm
Install ruby version - 2.5.3
Install rails - gem install rails - version - 5.2.1

### Create rails app

rails new PollsAndSurveys --database=postgresql

### Create gemset
rvm use 2.5.3@pas --create

### Install react using webpacker

install node - using nvm - nvm install 11.1.0

brew install yarn

add webpacker gem to gem file

rails webpacker:install

You need to allow webpack-dev-server host as allowed origin for connect-src.
This can be done in Rails 5.2+ for development environment in the CSP initializer
config/initializers/content_security_policy.rb with a snippet like this:
policy.connect_src :self, :https, "http://localhost:3035", "ws://localhost:3035" if Rails.env.development?


rails webpacker:install:react
yarn install

Need to add loader for sass in webpack/development.js

### installing jest
https://jestjs.io/docs/en/getting-started
fixing sass error - https://jestjs.io/docs/en/webpack


### Starting server
web: bundle exec rails s
webpacker: ./bin/webpack-dev-server

