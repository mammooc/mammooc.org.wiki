# How to update the ruby version

This page explains on a step-by-step basis, how to update the ruby version in the repo and on local machines as well.

## Local changes on your computer

1. Install the new ruby version on your local computer, e.g. `rvm install 2.3.0`
2. Set the new ruby version to be used, e.g. `rvm use 2.3.0 --default`. Remove the `--default` flag if you have other projects or don't want the new version to be the default. You can see all installed versions by invoking the command `rvm list`.
3. Install the gem `bundler`: `gem install bundler`
4. Install the gems listed in the Gemfile.lock: `bundle install`

### IntelliJ changes

Use the following to update your local project settings in IntelliJ:

1. Open the project settings via "File > Project Structure"
2. Set the new SDK: "Project > Project SDK > RVM: ruby-2.3.0 (without @Global)"
3. Change the modules "Modules > Gems (tab) > Module SDK: RVM: ruby-2.3.0 (without @Global)"
4. Save your changes and exit with "OK".

## Global changes in the repo

1. Update the ruby version in the Gemfile, e.g. to `ruby '2.3.0'`
2. Change the base image for Docker in the Dockerfile, e.g. to `FROM ruby:2.3.0`
3. Update the bundle by executing `bundle update` to the newest available versions
4. Commit your changes
