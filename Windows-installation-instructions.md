**Installation Instructions for bayarea_urbansim data regeneration scripts**

This document lists the Windows installation steps for the bayarea_urbansim base-year data regeneration scripts. This allows you to generate a bayarea_v3.h5 model input file. 

**Steps**

**1.**	Download and install Git

    a.	    https://git-scm.com/downloads

**2.**	Download and install 64-bit Python 2.7 Anaconda installer

    a.	    https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda-2.2.0-Windows-x86_64.exe

    b.	    Other versions available at:  https://store.continuum.io/cshop/anaconda/

**3.**	Download and install Postgres

    a.	    http://get.enterprisedb.com/postgresql/postgresql-9.4.2-1-windows-x64.exe

    b.	    After installation, use postgres' "Application Stack Builder" to install PostGIS

    c.	    Add C:\Program Files\PostgreSQL\9.4\bin to your PATH environmental variable if not already there (edit this if different postgres version used)

**4.**	Install additional Python dependencies

    a.	    From command prompt type:

        i.	conda install gdal

        ii.	conda install sqlalchemy=0.9.9

        iii.	pip install pandana GeoAlchemy2

    b.	    Download wheel for psycopg2

        i.	Browse to http://www.lfd.uci.edu/~gohlke/pythonlibs/#psycopg

        ii.	Download a wheel for 64-bit python 2.7 (e.g. psycopg2-2.5.5-cp27-none-win_amd64.whl)

        iii.	From command prompt type, navigate to directory containing downloaded wheel, then type  “pip install psycopg2-2.5.5-cp27-none-win_amd64.whl” to install the downloaded python wheel

**5.**	Install UrbanSim.  From command prompt type:

    a.	    git clone https://github.com/synthicity/urbansim

    b.	    cd urbansim

    c.	    python setup.py develop

**6.**	Install spandex.  From command prompt type:

    a.	    git clone https://github.com/synthicity/spandex

    b.	    cd spandex

    c.	    python setup.py develop

**7.**	Get code for the bayarea_urbansim data regeneration scripts

    a.	    git clone https://github.com/synthicity/bayarea_urbansim

**8.**	In your home directory (e.g. on windows C:/users/username), create a ".spandex" directory and in this directory create a text file named "user.cfg".

    a.	    Populate text file with postgres database settings.  

    b.	     E.g.: see sample at bottom of this wiki page

**10.**	 If the postgres database specified in the config file doesn't already exist, create it (e.g. use PgAdmin).

**11.**	If the input data directory specified in the config file doesn't already exist, create it and populate with the contents of MTC's online Box directory.  

    a.	    In this data directory, also create an 'out' folder-  this is where the data regeneration script output (e.g. the hdf5 file, summary indicators) will go.

**12.**	If planning to export data to the Urban Canvas database from this machine, configure pgpass.conf (credentials for exporting to the database)

    a.	    Pgpass.conf is typically located in:  C:\Users\username\AppData\Roaming\postgresql

    b.	    Open in text editor, and add a line that says:

        i.	urbancanvas.cp2xwchuariu.us-west-2.rds.amazonaws.com:*:mtc:PASSWORD GOES HERE



***

**Sample config file (user.cfg)**

`[database]`

`database = mtc`

`user = postgres`

`password = postgres`

`host = localhost`

`port = 5432`

`[data]`

`directory = C:\\mtc\\badata`

`srid = 2768`
