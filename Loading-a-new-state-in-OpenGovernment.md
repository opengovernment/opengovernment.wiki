Here's how to load a new state in a production OpenGovernment environment.

## Grab the openstates data
    LOAD_STATES=NJ RAILS_ENV=production rake fetch:openstates

## Grab the Congressional District boundaries
    LOAD_STATES=NJ RAILS_ENV=production rake fetch:boundaries

## Load all the available data for NJ; some tasks will need to run for all states
    LOAD_STATES=NJ RAILS_ENV=production rake load:all

## your delayed_job worker should take up the task of loading contributions for the state; be sure it is running, or start it with bin/delayed_job start

## when ready for the state to appear publicly:
    LOAD_STATES=NJ RAILS_ENV=production rake launch_state
