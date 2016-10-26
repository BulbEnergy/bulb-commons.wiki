# Setup
## Notes
- You need to be connected to the VPN to do Junifer API calls which are essential for opperation.
- All applications start under `docker.dev` host.  You should use this host because of CORS setup - 3rd party plugins like Auth0 allow requests only from `docker.dev` host. 

## Ubuntu
```
Install Docker 

sudo usermod -aG docker $USER
bashrc > export DOCKER_CERT_PATH=~/.docker

https://docs.docker.com/engine/security/https/ in ~/.docker

http://stackoverflow.com/questions/30127580/docker-opts-in-etc-default-docker-ignored
DOCKER_OPTS="--tlsverify --tlscacert=ca.pem --tlscert=server-cert.pem --tlskey=server-key.pem -H=0.0.0.0:2376"

Add 127.0.0.1 docker.dev entry for etc/hosts

You will need to import a copy of the staging mysql database into your local mysql. 
```

## Addresses
|   Name	|   Address	|
|---	|---	|
|   API endpoints:	|    http://docker.dev:81/	|
|   Graphite	|   http://docker.dev:83/	|
|   Node Remote Debug Port:	|    http://docker.dev:5859	|

## Useful Commands
|   	|   	|
|---	|---	|
|   Portal/Switching Site use local API	|   BULB_API_CONFIG=http://docker.dev:81/config ./start.sh	|
|   Stop All Containers from host: 	|   docker stop $(docker ps -a -q)	|
|   Remove all instances |   docker rm $(docker ps -a -q)	|
| Read Logs from host: | docker logs -f `docker ps | grep "sh /code/build/scrip" | awk '{print $1}'` |
| Recompile Vendor.js | make frontend_compile |
| Recompile CSS and JS and Jade | gulp watch |
