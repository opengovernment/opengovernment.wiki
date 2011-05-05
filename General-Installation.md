## General Installation

Once you've satisfied the prerequisites, this should work on all platforms.

Get a copy of the code:

    git clone http://github.com/opengovernment/opengovernment.git
    cd opengovernment
    git submodule init
    git submodule update
    bundle install

Set up your `config/database.yml` and `config/api_keys.yml` (see `api_keys.yml.example`). For a basic dev/test installation, you should only need the Vote Smart API key.
Now create your database role and give it superuser privileges:

    psql postgres
    CREATE ROLE opengovernment WITH SUPERUSER LOGIN CREATEDB;
    \q

### Importing the full dataset (takes 2+ hours)

To import the full dataset, run `rake install`.

  * Rake install will set up the database, install the PostGIS SQL components, install fixtures, and download and install datasets.
  * You can provide a comma-separated list of state abbreviations in a LOAD_STATES env variable to rake install. Otherwise, the default "loadable" states will be loaded, as specified in the lib/tasks/fixtures/states.yml file.

### OR import test data right away

Alternatively, you can quickly get up and running with `rake install_dev`. This will import YAML fixtures and give you enough of a database to browse the site.

## Start your engines

Once the install is complete, build the Sphinx index and start the Sphinx server:

    rake ts:rebuild

Then start Rails with `bin/rails s`.

OpenGovernment uses subdomains, so to access the site you'll find the `127localhost.com` domain helpful. This is a domain for which all subdomains point to localhost. So if you visit, for example, `http://tx.127localhost.com:3000`, you should see the Texas OpenGovernment site.

## Finalizing your GeoServer Setup

Once you have GeoServer running, there are further setup steps.

You'll want to [sign in to your local GeoServer](http://localhost:8080/geoserver/web/):
    GeoServer: http://localhost:8080/geoserver/web/
    Default username: admin
    Default p/w: geoserver

Add a new Store for OpenGovernment. Here are the details:
    Data Source: PostGIS
    Workspace: cite
    Date Source Name: og
    Database User & PW should match your database.yml

You'll want to add two new Layers to the `og` Store as well. You'll only need to set the name and title on these--all other settings can remain default. The layers should be called `v_district_people` and `v_district_votes`.


## Tests
To prepare the test database: `RAILS_ENV=test rake db:test:prepare`.
Then, to run all tests: `rake`.

You can use autotest or spork. To fire up the spork-based drb server, run `script/spec_server`

## Troubleshooting

Many bill versions and documents in state legislatures have FTP URLs associated with them. Ruby 1.8.7's Net::FTP does not negotiate passive FTP and will hang if you are using iptables without the `ip_conntrack_ftp` module.

In `/etc/sysconfig/iptables-config`, add it to `IPTABLES_MODULES`:

    IPTABLES_MODULES="ip_conntrack_netbios_ns ip_conntrack_ftp"
