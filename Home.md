## [[Install on Ubuntu]] or [[on Mac OS X|Install on Mac OS X]]

OpenGovernment is a Ruby on Rails application for aggregating and presenting open government data.

# Overview

This project powers [OpenGovernment.org](http://opengovernment.org) and was started by the [Participatory Politics Foundation](http://ppolitics.org).

We hope you'll get involved! Read our [Contributors' Guide](https://github.com/opengovernment/opengovernment/blob/master/CONTRIBUTING.md) for details.

  * Mailing list: Join our [developer list](http://groups.google.com/group/opengovernment/).
  * IRC: Find us in chat.freenode.net channel [#opengovernment](irc://chat.freenode.net/opengovernment).
  * [Pivotal Tracker](http://pivotaltracker.com/projects/64842) is our day-to-day project management space
  * Bugs? [Lighthouse](https://participatorypolitics.lighthouseapp.com/projects/47665-opengovernment/overview) is where they go.


# Prerequisites
OpenGovernment relies on the following packages. Full instructions for prerequisites on Ubuntu and Mac OS X are below.

  * [Git](http://git-scm.com/)
  * Ruby Enterprise Edition 1.8.7 recommended (install via [RVM](http://rvm.beginrescueend.com/))
  * [Bundler](http://gembundler.com/) for rubygem installation
  * PostgreSQL 8.4
  * [PostGIS](http://postgis.refractions.net/) (which requires the [proj4](http://trac.osgeo.org/proj/) and [geos](http://trac.osgeo.org/geos/) libraries)
  * [ImageMagick](http://www.imagemagick.org/) image processing library
  * [Sphinx](http://www.sphinxsearch.com/) is required. [Here are the install instructions](http://freelancing-god.github.com/ts/en/installing_sphinx.html). You can locate your `pg_sql` include directory using `pg_config --pkgincludedir`
  * [GeoServer](http://geoserver.org/display/GEOS/Welcome), if you want to see vote maps
  * [MongoDB](http://mongodb.org/) for page view count support
