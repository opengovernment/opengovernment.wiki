# Easy Install

We've provided a set of [shell scripts](https://github.com/opengovernment/opengovernment-install) that install the OpenGovernment site on a copy of Ubuntu.

1. Start with a copy of Ubuntu 11.04. The OpenGovernment install scripts were tested on clean installs of [Ubuntu server](http://www.ubuntu.com/server/get-ubuntu/download) in a virtual machine using [VirtualBox](http://www.virtualbox.org/). VirtualBox is free, works great, and runs under Windows, OS X, and Linux. [VMWare](http://www.vmware.com/) would work fine, too, if you prefer that.

2. The scripts do have one prerequisite: git. And if you want to download a read-write copy of your own fork of opengovernment, you will need to [exchange ssh keys](http://help.github.com/linux-key-setup/) between github and your new Ubuntu machine before you run the script.

3. So the procedure, briefly, is this:

        sudo apt-get install git

        (If you want to get a read-write repository: ssh-keygen, then exchange ssh keys with git)
    
        git clone git@github.com:opengovernment/opengovernment-install.git
        cd opengovernment-install
        sudo ./install_on_ubuntu_1010 your_ubuntu_username [your_opengovernment_fork_github_url] [password_for_new_psql_account]

The script has these options:

* Your username. 
* [Optional] The url to your opengovernment repository, if you have your own fork. This defaults to a read-only copy of the main repository.
* [Optional] A password for the new postgresql user. This defaults to 'foobar'. Pretty secure, huh? You might want to provide your own.

Once the script is done, you will need to make the config/database.yml and config/api_keys.yml files. There are sample files in config/ to get you going.

Then you should be ready to install data with `rake install` and get going. See [[General Installation]] if you need help with the final steps.

# Manual Install

## Install the Prerequisites

Pop open a terminal and run the following commands to get started.

### Libraries & Build Tools

These are used by gems like nokogiri or by our install scripts:

    sudo apt-get install bison openssl libreadline5 libreadline5-dev curl zlib1g zlib1g-dev libssl-dev libxml2-dev libxslt-dev libxml2-dev

### Git

    sudo apt-get install git-core

### PostgreSQL and PostGIS

    sudo apt-get install libpq-dev libkdb5-4 postgresql-8.4 postgresql-doc-8.4
    sudo apt-get install postgis postgresql-8.4-postgis

### Sphinx

    sudo apt-get install sphinxsearch

### ImageMagick

    sudo apt-get install imagemagick

#### Ruby & Bundler

    sudo apt-get install ruby-full rubygems

For the ffi gem, you'll need:

    sudo apt-get install libffi-ruby

Then install bundler:

    sudo gem install bundler

The bundle executable may not be in your path. If not, run:

    sudo ln -s /var/lib/gems/1.8/bin/bundle /usr/local/bin/bundle
    
### MongoDB (optional, for page view tracking)

For Ubuntu 10.10, add this line to `/etc/apt/sources.list`:

    deb http://downloads.mongodb.org/distros/ubuntu 10.4 10gen

Then run:

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
    sudo apt-get update
    sudo apt-get install mongodb-stable

That should do it, but [other Ubuntus are covered on MongoDB's site](http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages).

### GeoServer (optional, for vote maps)

These are the prerequisites for GeoServer:

    sudo apt-get install java-common default-jre-headless tomcat6

This is the tricky part:

    sudo -u tomcat6 -s
    cd /var/lib/tomcat6/webapps
    wget 'http://downloads.sourceforge.net/geoserver/geoserver-2.0.2-war.zip'
    unzip geoserver-2.0.2-war.zip && rm geoserver-2.0.2-war.zip
    exit

Now, change the `JAVA_OPS` line in /etc/default/tomcat6 to:

    JAVA_OPS="-jvm server -Djava.awt.headless=true -Xmx256M"

And restart tomcat:

    sudo service tomcat restart

GeoServer should now be available at [http://localhost:8080/geoserver/web/](http://localhost:8080/geoserver/web/)
Below, there are full instructions on setting up GeoServer to work with OpenGovernment.

### DocSplit dependencies (optional, for DocumentCloud Viewer support)

Follow the instructions on [DocSplit's site](http://documentcloud.github.com/docsplit/#installation) for full dependency install instructions. Among the optional items, you will only need tesseract.

## Continue the manual install with the [[General Installation]].
