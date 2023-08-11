No specific order for this list.

To do:
* Migrate deployer to another type of CherryServer as Smart is reaching EoS. https://github.com/Stremio/stremio-beamup/issues/33
* As CherryServers are bare metals, the better way would be to add another node and load balance probably (couldn't find a way to increase RAM for example).
* Monitor Docker Swarm and Nginx with more specialized software like APM, Elastic Stack, etc.
* Nginx and OS tunning.
* Creating a workflow that allow changes to be tested in an testing environment before production.
The environment can be temporal. This can allow more "aggressive" changes that we are unsure of its results, load balance testing and just general testing in general that can help improve stability of the service. The workflow can be just a manual process for starter.
* Add servers to Icinga and continue troubleshooting sysstat service for basic resources monitoring and historical data (memory, CPU, etc.).
* Update versions of middleware (docker swarm, etc.).

Done:
* Lower swappiness value
* Monitor services with PingDom (Insights).
* [easynews addon not running - docker image exists and doesn't show in catalog #35](https://github.com/Stremio/stremio-beamup/issues/35)
