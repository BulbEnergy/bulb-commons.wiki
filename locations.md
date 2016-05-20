## Development:
All applications start under `docker.dev` host.  You should use this host because of CORS setup - 3rd party plugins like Auth0 allow requests only from `docker.dev` host

## Tools
 - Logs: https://logs.nbcdn.io/ - filter logs by `source:bulb-prod-join` for production portal and `source:bulb-prod-join` for JoinSite
 - TrackJS: https://my.trackjs.com/customer/Login
 - Mandrill: https://mandrillapp.com/login/
 - Auth0: https://manage.auth0.com/
 - Stripe https://dashboard.stripe.com/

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