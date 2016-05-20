## Development:
All applications start under `docker.dev` host.  You should use this host because of CORS setup - 3rd party plugins like Auth0 allow requests only from `docker.dev` host

## Staging:
  - Marketing: dev.bulb.co.uk
  - JoinSite: join.dev.bulb.co.uk
  - Portal: portal.dev.bulb.co.uk

# Production
  - Marketing: bulb.co.uk
  - JoinSite: join.bulb.co.uk
  - Portal: my.bulb.co.uk


### Warning:
on Production all sites run under https mode, where staging/development runs only on http mode