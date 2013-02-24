Here's how to load a new state in a production OpenGovernment environment.

The `LOAD_STATES` variable can contain one or more comma-separated state abbreviations.

```sh
# Get OpenStates data and congressional district boundaries:
LOAD_STATES=NJ RAILS_ENV=production rake fetch:all
# Load data for NJ (some tasks will run for all states):
LOAD_STATES=NJ RAILS_ENV=production rake load:all
# delayed_job loadings contributions for the state:
bin/delayed_job start
# When ready for the state to appear publicly:
LOAD_STATES=NJ RAILS_ENV=production rake launch_state
# Rebuild Thinking Sphinx:
rake ts:rebuild
```