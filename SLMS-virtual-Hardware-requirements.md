
Defining generic hardware requirements for SLMS is not possible since portals can may have different requirements depending on:
* The geospatial dataset: How many layer? Which type? How big are them in terms of raster resolution or number of features?
* How many concurrent requests we want to support?

So below there are some guidelines in order to properly dimension CPU, Memory, hard disk and some notes about the hypervisor.

> keep in mind that 99% of the times bad performances depends on bad data optimization

## CPU
* **2 Virtual cores** for *training environments* on a workshop virtual machine.
* **4 Virtual cores** for *production systems* (assuming to have all the machine dedicated to the SLMS).

If the system must support a high-traffic rate the deployment of a geoserver cluster split on multiple virtual  machine should be taken in account. Anyway in case of a standard single-machine system 4 virtual CPU are in general enough in order to properly deal with high resolutions data (raster or vector) and a relevant amount of incoming traffic.

## Memory
These are the main memory requirement for each of the applications as configured by default in the chef cookbook:

* **stg_geobatch** heap max  512 MB perm max 64 MB
* **stg_geoserver** heap max 512 MB perm max 128 MB
* **stg_geostore** heap max 256 MB perm max 64 MB
* **diss_geostore** heap max 256 MB perm max 64 MB
* **diss_geoserver** heap max 512 MB perm max 128 MB
* **postgres** shared buffers** 24 MB

So **2/2.5 GB** seems to be a good value for a *training virtual machine*.

These values are good for training and demo environments but for a production system these are the suggested values, to tune later after some testing

* **stg_geobatch** heap 1024 MB perm 128 MB
* **stg_geoserver** heap 512 MB perm 256 MB
* **stg_geostore** heap 256 MB perm 64 MB
* **diss_geostore** heap 256 MB perm 64 MB
* **diss_geoserver** heap 2048 MB perm 256 MB
* **postgres** shared buffers** increase the shared buffers as suggested in the [Postgres documentation](http://www.postgresql.org/docs/9.1/static/runtime-config-resource.html#GUC-SHARED-BUFFERS)

*Note that we are referring about static memory values here and not maximum heap and permgen value as in the training case* 

So **6 GB seems a good average value** to suggest for a *production system*. 4 GB can also be ok in case the staging system is usually keep off.

## Disk space
This is absolutely dependent on the data we want to manage. In a *production environment* is strongly suggested to deploy the infrastructure in a **disk partition with at least 100GB of space** in order to avoid disk capacity issues in the future. Remember that more virtual disks can be added for data storage later.

Since the *trainings* usually use resampled data **20 GB of disk space** is enough for host all application and some sampled data.

## Hypervisor
The team in Rome work with VMware products, using:
* A type2 hypervisor called  **VMware player (versions 5/6)** to run workshops and create reference/development environment
* A type1 hypervisor called **VMware ESXi (version 5.x)** to run production virtual machines and common test environments.

Although is not a strict requirement when it is possible is always preferable to work with these hypervisors.

