No specific order for this list.

To do:

* As CherryServers are bare metals, the better way would be to add another node and load balance probably (couldn't find a way to increase RAM for example).
* Monitor Docker Swarm and Nginx with more specialized software like APM, Elastic Stack, etc.
* Nginx and OS tunning.
* Add some monitoring to servers.
* Troubleshoot sysstat service for basic resources monitoring and historical data (memory, CPU, etc.).
* Update versions of middleware (docker swarm, etc.).
* Limit cpu, ram and disk usage by addons/containers.

Done:
* Migrate deployer to another type of CherryServer as Smart is reaching EoS. https://github.com/Stremio/stremio-beamup/issues/33
* Lower swappiness value
