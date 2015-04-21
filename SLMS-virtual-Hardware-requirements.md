An accurate definition of the hardware requirements for SLMS is not possible as it depends on:
* The geospatial datasets we need to deal with: How many layers? Which type? How big are they in terms of resolution (raster files) or number of features (vector files)?
* How many concurrent requests do we need to support?

With this taken into account, please find below some generic guidelines to properly dimension CPU, RAM, hard disk, and some notes about the hypervisor.

> Keep in mind that 99% of the times bad performances depends on bad data optimization

## CPU
* **2 Virtual cores** for *training environments* on a workshop virtual machine.
* **4 Virtual cores** for *production systems* (assuming that the whole machine is dedicated to the SLMS portal).

If the system must support a high-traffic rate, the deployment of a GeoServer cluster split on multiple virtual  machine should be taken in account. Anyway, for a standard single-machine system, 4 virtual CPUs are in general enough to properly deal with high resolutions data (raster or vector) and a _reasonable_ amount of incoming traffic.

## Memory

### Training or demo environments

These are the main per-application memory requirements, as configured by default by the Chef cookbook:

* **stg_geobatch** heap max 512 MB perm max 64 MB
* **stg_geoserver** heap max 512 MB perm max 128 MB
* **stg_geostore** heap max 256 MB perm max 64 MB
* **diss_geostore** heap max 256 MB perm max 64 MB
* **diss_geoserver** heap max 512 MB perm max 128 MB
* **postgres** shared buffers** 24 MB

Therefore, **2/2.5 GB** RAM seems to be a good value for a *training virtual machine*.

### Production systems

* **stg_geobatch** heap 1024 MB perm 128 MB
* **stg_geoserver** heap 512 MB perm 256 MB
* **stg_geostore** heap 256 MB perm 64 MB
* **diss_geostore** heap 256 MB perm 64 MB
* **diss_geoserver** heap 2048 MB perm 256 MB
* **postgres** shared buffers** increase the shared buffers as suggested in the [Postgres documentation](http://www.postgresql.org/docs/9.1/static/runtime-config-resource.html#GUC-SHARED-BUFFERS)

*Please note that for production systems we are referring to static memory values and not to the maximum heap and permgen values as for the training environments*; The value above can be tuned after some testing.

In the case of production systems, **6 GB seems to be a good average value** to suggest for a *production system*. 4 GB can also be ok if the staging system is not used and the related Tomcat instances are turned off.

## Disk space
The required disk size depends on the amount of data we need to manage. In order to avoid potential disk capacity issues, on a *production environment* it is strongly suggested to deploy the infrastructure on a **disk partition with at least 100GB of space**. Remember that supplementary virtual hard disks can be added, or existing virtual disks can be expanded, when further data storage is needed. It is advisable to dedicate a separate hard disk to the `/var` directory, where the Chef installer locates all the portal related directories and configuration files.

In the case of trainings, since low resolution data are normally used, **20 GB** should be enough to host the applications and sample data.

## Hypervisor
The team in Rome work with VMware products, using:
* A type2 hypervisor called  **VMware player (versions 5/6)** to run workshops and create reference/development environment
* A type1 hypervisor called **VMware ESXi (version 5.x)** to run production virtual machines and common test environments.

Although is not a strict requirement when it is possible is always preferable to work with these hypervisors.

## Operating System
The suggested operating system to use is **Ubuntu 12.04 (Precise Pangolin) 64bit LTS - server distribution** for production systems and its desktop version for training environments.

> The suggested minor release is the **12.04.5** but it needs for a fix after a fresh installation. [Follow these rules](https://github.com/slms4redd/chef-slms-portal/wiki/Ubuntu-12.04.5-required-fix) to fix it.

We are planning to support ``Ubuntu 14.04 LTS (Trusty Tahr) 64bit LTS`` but the chef-cookbook requires major changes in order to run properly on thet OS.

Any other Debian-based distributions **should** work with the slms-chef-cookbook although they haven't been tested yet.

``CentOS 6.x`` and the related Redhat version **should** work with a little change in the tomcat start/stop scripts ( see [here](https://github.com/geosolutions-it/scripts/tree/master/tomcat-mngmt) )

``CentOS 7.x`` series need for new tomcat scripts since it use *systemd* instead of the *systemV init* for processes management.

In case of manual deployment (NOT RECOMENDED) any recent Linux distribution could be suitable to host the SLMS applications.

``Windows`` platforms are not supported at all.




