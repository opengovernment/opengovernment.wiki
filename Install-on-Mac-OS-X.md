# Install Prerequisites

### Basics / Build Tools

Start by installing [Xcode](http://developer.apple.com/technologies/tools/xcode.html), then [install Homebrew](https://github.com/mxcl/homebrew/wiki/installation).

If you're using rvm:

    rvm install ree # recommended
    rvm --create ree@og
    rvm use ree@og

Then run:

    brew update
    brew install postgresql

**Note: OS X 10.7 Lion users:** make sure the path for PostgreSQL is [set up properly](/opengovernment/opengovernment/wiki/PostgreSQL-path-on-Mac-OS-X-10.7-Lion) before continuing. 

Now initialize the database, specifying the default encoding, like this:

    initdb /usr/local/var/postgres -E utf8

Now startup postgres using the commands shown in `brew info postgresql`

If you're using rvm

    gem install bundler

Now install PostGIS and Sphinx:

    brew install postgis sphinx

Otherwise:

    sudo gem install bundler

#### MongoDB (optional, for page view tracking)

    brew install mongodb
    
Then startup MongoDB using the commands shown in the installer.

### GeoServer (optional, for vote maps)

Download and run the [GeoServer Mac installer](http://geoserver.org/display/GEOS/Stable), then startup GeoServer

GeoServer should now be available at [http://localhost:8080/geoserver/web/](http://localhost:8080/geoserver/web/)
Below, there are full instructions on setting up GeoServer to work with OpenGovernment.

### Docsplit dependencies (optional, for DocumentCloud Viewer support)

Follow the instructions on [Docsplit's site](http://documentcloud.github.com/docsplit/#installation) for full dependency install instructions. Among the optional items, you will only need tesseract.

### Now continue with the [[General Installation]].
