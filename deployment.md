# Deployments
## Notes
- Dev 1 and 2 use service links. These sometimes disapear due to a bug in rancher and need to be setup again.
- Production has dedicated mysql and redis so does not use service links.
- When any service returns 503 it usually means the link between container and LB is broken. Redeploy the upgrade to fix.
- Production deployments need to be explicitly cleared by the project manager
- Be very careful specifying docker images that exist.

## Staging Deployment
1.  Git Flow: Feature branch 
2.  Git Flow: Feature complete to dev
3.  Git Lab:  Wait for container to be built in pipeline
4.  Rancher: Start new tagged container in staging enviroment 
5.  Ranger: Replace old container with new container in staging enviroment 

## Production Deployment
1.  Git Flow: Feature branch 
2.  Git Flow: Feature complete to dev
3.  Git Lab: Merge Dev into Master while reviewing code.
4.  Git Lab: Cancel Docker container build for master branch
5.  Git Lab: Create new tag and wait for container to be built
6.  Rancher: Start new tagged container
7.  Ranger: Replace old container with new container

##  Rollback
1. Rancher: Start previous tagged container
2. Rancher: Replace new container with old container 

