# History Of Bulb
Reducing back office and undercutting other green energy suppliers. 

# Tools Used
- [Desk.com](http://desk.com) - Support Desk/Chat provider
- Junifer - API we use that to enrol users and manage their account (retrieve bills,statements, submit meter readings etc) [Documentation](api_specs)
- EHL - Quote Engine [Documentation](api_specs)
- Echoes database - National Grid database of MPAN and MPAN numbers.
- [TrackJS](https://my.trackjs.com/customer/Login) - API for tracking JS errors
- [Auth0](https://manage.auth0.com/) - Handles SSO Social Logins and stores backup user registration blobs.
- [MailChimp](http://mailchimp.com)- Handles bulk email sending and templates.
- [Mandrill](https://mandrillapp.com/login/) - Mailchimp service for sending templated emails
- [Segment](https://segment.com/) - Analyitics
- [Mixpanel](https://mixpanel.com/) - Analytics
- [Logs](https://logs.nbcdn.io/) - Graylog, filter logs by source:bulb-prod (Only backend logs)
- [Stripe](https://dashboard.stripe.com/) - Payment Processor
- [Rancher](http://nb-master:8080/apps) - Docker conatiner managment

# Projects
## JoinSite/Switching Site
Frontend app used to enrol users with Bulb
- Local: http://docker.dev
- Staging: http://join.dev.bulb.co.uk
- Staging2: http://join2.dev.bulb.co.uk
- Production: http://join.bulb.co.uk

### Git
https://git.nbcdn.io/agency/BulbEnergy-SwitchingSite

### Tech
Angular1.4, Typescript 1.4, Jade, Sass

## Portal/MyBulb
Frontend app a users dashboard
- Local: http://docker.dev
- Staging:  http://my.dev.bulb.co.uk
- Staging2: http://my2.dev.bulb.co.uk
- Production: http://my.bulb.co.uk

### Git
https://git.nbcdn.io/agency/BulbEnergy-Portal

### Tech
Angular1.4, Typescript 1.4, Jade, Sass, Commons Angular module and sass shared libraries

## API
Backend API that serves data for all frontend sites
- Staging: http://api.dev.bulb.co.uk
- Staging2: http://api.dev2.bulb.co.uk
- Production: http://api.bulb.co.uk

### Tech
Node, Typescript 1.8, Hapi, Redis, Mysql,

### Git
https://git.nbcdn.io/agency/BulbEnergy-API

### PhpMyAdmin
- Local: http://docker.dev:8888 (only on API stack)
- Staging: http://bulb-dev:8103
- Production: http://bulb-db1/sql-admin

## MarketingSite
This is a simple PHP-driven Marketing website using the wordpress CMS simple. This has a number of additional administrator tools built into it.
- Local: http://bulb.dev
- Staging: http://dev.bulb.co.uk
- Staging2: http://dev2.bulb.co.uk
- Production: http://bulb.co.uk

### Admin
%URL%/3hy5r7w

### Tech
Wordpress, Symfony 1.x, Beanstalk, Forum Vanilla (hosted by Vanilla)

### Git
 https://neverbland.beanstalkapp.com/bulb



### Warning:
on Production all sites run under https mode, where staging/development runs only on http mode