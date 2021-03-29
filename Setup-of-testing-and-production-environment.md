We have currently deployed the software on 2 virtual machines. The virtual machines have access to an NFS mounted data directory where we receive the incoming files from the sensor sites and also store the outgoing files before they are pushed to TCEQ.

The virtual machines are running Red Hat Enterprise Linux Server release 7.9.

We use a stack of Node (manged via n) and Meteor. The front-end is served via an Apache proxy. 

We also use PM2 to manage all processes. We run a backend process for each site to ingest and aggregate data automatically. 