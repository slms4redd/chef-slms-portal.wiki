###SLMS lite-installer
UPDATE 19/10/2016

####PROBLEMS
* Rename also the current geoserver datadir in `geoserver` instead of `diss_geoserver`. The distinction between `diss` and `stg` geoserver should be only at container level, not at datadir level, they use the same now.



####Check passed
* stg_geostore IS NOT deployed
* diss_geoserver and stg_geoserver share the same datadir */var/diss_geoserver/data* and both GUIs work
* stg_geobatch has the right flows: *reprocessFlow*, *ingestionFlow*, *ingestionStaticVectorData*, *ingestionStaticRasterData*, the GUI works
* admin app works (but since geostore doesn't work it crashes after login)
* **FIXED** use the tomcat 7.0.65 instead of 7.0.62
* **FIXED** remove old input dir flow folders (old = folders belong to deleted flows)
* **FIXED** the ingestStaticRasterData flow still try to publish in the ext dir of stg_geoserver, but it has been deleted...
* **FIXED** A renaming is required: remove prefix **diss_** from *diss_geostore* (webapp and db)
* **FIXED** remove stg_geostore script
* **FIXED. use the 7.0.65 version of tomcat** portal doesn't work: *PWC6033: Unable to compile class for JSP* is it due to the tomcat7 usage with old portal? wasn't this fixed? see [this](http://178.33.8.116/portal/)
* **FIXED. wrong DB password** no payload in diss_geostore responses and logs seems stucked, apache logs the request, same behaviour accessing directly to tomcat HTTP connector. see [this](http://178.33.8.116/diss_geostore/rest)

