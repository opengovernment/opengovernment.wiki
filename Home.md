## [[Install on Ubuntu|Install on Ubuntu (10.10)]] or [[on Mac OS X|Install on Mac OS X]]

OpenGovernment is a Ruby on Rails application for aggregating and presenting open government data.

# Prerequisites
OpenGovernment relies on the following packages. Full instructions for prerequisites on Ubuntu and Mac OS X are below.

  * [Git](http://git-scm.com/)
  * REE 1.8.7 recommended; 1.9.2 works (install via [RVM](http://rvm.beginrescueend.com/))
  * [Bundler](http://gembundler.com/) for rubygem installation
  * PostgreSQL 8.4
  * [PostGIS](http://postgis.refractions.net/) (which requires the [proj4](http://trac.osgeo.org/proj/) and [geos](http://trac.osgeo.org/geos/) libraries)
  * [ImageMagick](http://www.imagemagick.org/) image processing library
  * [Sphinx](http://www.sphinxsearch.com/) is required. [Here are the install instructions](http://freelancing-god.github.com/ts/en/installing_sphinx.html). You can locate your `pg_sql` include directory using `pg_config --pkgincludedir`
  * [GeoServer](http://geoserver.org/display/GEOS/Welcome), if you want to see vote maps
  * [MongoDB](http://mongodb.org/) for page view count support
  * [pdftk](http://www.pdflabs.com/docs/install-pdftk/) and [tesseract](http://code.google.com/p/tesseract-ocr/) optional requirement for Docsplit dependency, process bills for document-viewer plugin.