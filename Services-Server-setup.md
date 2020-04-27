## General

rsyncd is running as a service on hnet.uh.edu

[pm2](https://pm2.io/doc/en/runtime/overview/?utm_source=pm2&utm_medium=website&utm_campaign=rebranding) is running running on hnet.uh.edu. PM2 keeps a list of our processes to be able to start, restart and stop them easily. All our HNET related Meteor processes are started in the background. We use the pm2 client to interact with them. Logging is also managed by pm2.

Each HNET site has it's own app to handle data import (backend). We have one Meteor app for web interface (front-end).

mongod is running on hnet.uh.edu (mongod data folder is local)

### Adding a site
1. Create an incoming data folder. That data folder needs to be listed during the site setup process in the web interface.
2. Create a pm2 managed process description file in json format. Copy an existing one and use a different port for the Meteor app. Start new pm2 process.
3. Update firewall rules for rsync service based on new site


All data files stored in the NFS mount: /hnet

- incoming data via rsync into /hnet/incomining/current[site folder]
- outgoing data that has been pushed via ftps in /hnet/outgoing/[year]/[month]/[date]

