## BUFR template conversion HOWTO

### Converting GTS observations from ECMWF to WMO templates

DB-All.e can be used for converting BUFR messages from one template to another while keeping the contents unchanged as much as possible, e.g. from the [ECMWF](http://www.ecmwf.int/) template, as for messages coming from the [MARS](http://www.ecmwf.int/services/archive/) archive, to the WMO template, which is the current worldwide standard for weather observation exchange and it is also required for conversion to netcdf when performing data assimilation with the [COSMO and ICON](http://www.cosmo-model.org) models. Both input and output templates must be known to DB-All.e in order to physically interpret the data and perform the conversion. The command to perform such a conversion to WMO template looks like:

    dbamsg convert --template=wmo inputobs.bufr > obs-wmo.bufr

This will decode the messages in `inputobs.bufr`, recode them one by one and send them to stdout (redirected to a file). The recoding is done using the WMO template most suitable for the type of observation being read; this works at the moment for observations like SYNOP, SHIP, TEMP/PILOT, aircraft reports and possibly others.
The conversion tries to keep as much information as possible but some information may be lost and/or not all the fields in the output template may be filled due to the different structure of the templates. Other templates are understood by DB-All.e, to see a full list, run `dbamsg convert --template=list`, while for getting more general help
use `dbamsg --help` or see the relevant manpages.

This conversion is necessary when using data from ECMWF archives for data assimilation with COSMO or ICON models, because the DWD data assimilation software does not correctly intepret some ECMWF-coded observations since, among the various non-standard features, they use some old low-precision descriptors for some variables.

In some cases it may be better to specify the desired specific template rather than just `wmo`, e.g. `--template=synop`, if input data are homogeneous.

If the final purpose is the [conversion to NetCDF for data assimilation with COSMO or ICON models](CosmoNetcdfConversion), an additional switch --bufr2netcdf-categories should be used:

    dbamsg convert --bufr2netcdf-categories --template=wmo \
     myobs.bufr > myobs-wmo.bufr

This will allow a fine manipulation of the BUFR category and subcategory information which makes the result more suitable for the successive conversion. (TODO document in detail the effect of `--bufr2netcdf-categories`)

### Converting observations from the DB-All.e generic template to WMO templates

DB-All.e uses internally the so-called "generic" template for coding observations in bufr; this template keeps track of all the internal DB-All.e metadata, but it does not use the standard WMO tables, thus it is decodable only with the DB-All.e/wreport tools. Data with this template can be downloaded e.g. from the Italian [Meteohub](https://meteohub.agenziaitaliameteo.it/app/datasets) platform. Since these data are strongly fragmented, e.g. one parameter per message, it is not possible to directly convert them to e.g. a WMO synop report, but they have to be temporarily loaded in a database, which is the main task that the DBAll-e package can perform. The simplest way to do this is to use a local, file-based sqlite database, e.g. in the following way, assuming that `meteohub_generic.bufr` is a bufr file coded with the DB-All.e generic template:

```
# create and clean the database
dbadb wipe --dsn=sqlite:localdb.sqlite
# import data, this operation can be repeated multiple times, adding each time new data
dbadb import --dsn=sqlite:localdb.sqlite meteohub_generic.bufr
# make a textual dump of the database for visualising the content (optional)
dbadb dump --dsn=sqlite:localdb.sqlite | less
# export the database content to a bufr file, coding the data with a WMO synop template
dbadb export --template=synop --dsn=sqlite:localdb.sqlite > synop.bufr
# Now i can safely remofe the database file
rm -f localdb.sqlite
```

Data coming from the Meteohub archive (local station networks) will have undefined values for the WMO block and station numbers, thus the application will have to cope with this situation.
