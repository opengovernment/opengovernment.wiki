Here's how to load a new state in a production OpenGovernment environment.
Th LOAD_STATES variable can contain one or more comma-separated state abbreviations.

### Grab the openstates data and Congressional District boundaries
    LOAD_STATES=NJ RAILS_ENV=production rake fetch:all

### Load all the available data for NJ; some tasks will need to run for all states
    LOAD_STATES=NJ RAILS_ENV=production rake load:all

### ...your delayed_job worker should take up the task of loading contributions for the state; be sure it is running, or start it with bin/delayed_job start

### when ready for the state to appear publicly:
    LOAD_STATES=NJ RAILS_ENV=production rake launch_state
