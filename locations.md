## Development:
All applications start under `docker.dev` host.  You should use this host because of CORS setup - 3rd party plugins like Auth0 allow requests only from `docker.dev` host

## Tools
- [Desk.com](http://desk.com) - Support Desk/Chat provider
- Junifer - API we use that to enrol users and manage their account (retrieve bills,statements, submit meter readings etc)
- EHL - Quote Engine
- Echoes database - National Grid database of MPAN and MPAN numbers.
- [TrackJS](https://my.trackjs.com/customer/Login) - API for tracking JS errors
- [Auth0](https://manage.auth0.com/) - Handles SSO Social Logins and stores backup user registration blobs.
- MailChimp- Handles bulk email sending and templates.
- [Mandrill](https://mandrillapp.com/login/) - Mailchimp service for sending templated emails
- Segment - Analyitics
- Mixpanel - Analytics
- [Logs](https://logs.nbcdn.io/) - Graylog, filter logs by source:bulb-prod (Only backend logs)
- [Stripe](https://dashboard.stripe.com/) - Payment Processor
- [Rancher](http://nb-master:8080/apps) - Docker conatiner managment

## Staging env:
  - Marketing: http://dev.bulb.co.uk
  - JoinSite: http://join.dev.bulb.co.uk
  - Portal: http://my.dev.bulb.co.uk
 - API: http://api.dev.bulb.co.uk

## Staging2 env:
  - Marketing: http://dev2.bulb.co.uk
  - JoinSite: http://join2.dev.bulb.co.uk
  - Portal: http://my2.dev.bulb.co.uk
  - API: http://api.dev2.bulb.co.uk

**Warning: All staging pages are password protected:**
```
user : bulb
password: h5VacHuyEzep3ju
```

# Production
  - Marketing: http://bulb.co.uk
  - JoinSite: http://join.bulb.co.uk
  - Portal: http://my.bulb.co.uk
  - API: http://api.bulb.co.uk


# Database management access (phpMyAdmin) : 
 - Development: http://docker.dev:8888 (only on API stack)
 - Staging: http://bulb-dev:8103
 - Production: http://bulb-db1/sql-admin

### Warning:
on Production all sites run under https mode, where staging/development runs only on http mode