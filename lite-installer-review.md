###SLMS lite-installer

####PROBLEMS
* portal doesn't work: *PWC6033: Unable to compile class for JSP* is it due to the tomcat7 usage with old portal? wasn't this fixed?
* no payload in diss_geostore responses and logs seems stucked, apache logs the request, same behaviour accessing directly to tomcat HTTP connector
* Although admin app works it has a diss_geostore configuration that break it

####Check passed
* stg_geostore IS NOT deployed
* diss_geoserver and stg_geoserver share the same datadir */var/diss_geoserver/data* and both GUIs work
* stg_geobatch has the right flows: *reprocessFlow*, *ingestionFlow*, *ingestionStaticVectorData*, *ingestionStaticRasterData*, the GUI works
* admin app works



