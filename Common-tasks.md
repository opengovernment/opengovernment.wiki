## Install

```sh
# https://github.com/opengovernment/opengovernment/wiki
# https://github.com/opengovernment/opengovernment-install
git clone http://github.com/opengovernment/opengovernment.git
cd opengovernment
git submodule init
git submodule update
rvm install ree
rvm use ree
sudo xcode-select -switch /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/
gem install rb-fsevent -v '0.4.1'
gem install bundler
bundle
cp config/database-example.yml config/database.yml
# update config/database.yml
cp config/api_keys.yml.example config/api_keys.yml
# update config/api_keys.yml
bundle exec rake db:create
powder link
bundle exec rake ts:rebuild
```

## Initial import

```sh
# You may need to change the_geom to geom in boundaries.rb.
FASTMODE=true bundle exec rake install
```

## Run tests

```sh
RAILS_ENV=test bundle exec rake db:prepare_without_fixtures
RAILS_ENV=test bundle exec rake db:test:prepare
RAILS_ENV=test bundle exec rake ts:rebuild
spork
bundle exec rake # in another shell
```

## Load a new state in a production OpenGovernment environment

The `LOAD_STATES` variable can contain one or more comma-separated state abbreviations.

```sh
# Get OpenStates data and congressional district boundaries:
LOAD_STATES=NJ RAILS_ENV=production bundle exec rake fetch:all
# Load data for NJ (some tasks will run for all states):
LOAD_STATES=NJ RAILS_ENV=production bundle exec rake load:all
# delayed_job loadings contributions for the state:
bin/delayed_job start
# When ready for the state to appear publicly:
LOAD_STATES=NJ RAILS_ENV=production bundle exec rake launch_state
# Rebuild Thinking Sphinx:
bundle exec rake ts:rebuild
```