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
  - Portal: my.dev.bulb.co.uk

**Warning: All staging pages are password protected:**
```
user : bulb
password: h5VacHuyEzep3ju
```

# Production
  - Marketing: bulb.co.uk
  - JoinSite: join.bulb.co.uk
  - Portal: my.bulb.co.uk

# Database management access (phpMyAdmin) : 
 - Development: http://docker.dev:8888 (only on API stack)
 - Staging: http://bulb-dev:8103
 - Production: http://bulb-db1/sql-admin

### Warning:
on Production all sites run under https mode, where staging/development runs only on http mode