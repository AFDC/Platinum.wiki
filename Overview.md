##Intro
Platinum is a Ruby on Rails application for the Atlanta Flying Disc Club's League Management System. It handles user management, registration, scheduling, and player notifications.

##Infrastructure & External Services
We use a collection of external services, gems, and technologies to speed development time and
keep from re-inventing the wheel. Here's a summary:

 - **Hosting** - [DigitalOcean](https://www.digitalocean.com/)
 - **CI/CD** - [Docker](https://www.docker.com/), [CircleCI](https://circleci.com/)
 - **Database** - MongoDB (via [Mongoid](https://docs.mongodb.com/ruby-driver/master/mongoid/#ruby-mongoid-tutorial))
 - **Jobs** - [Sidekiq](http://sidekiq.org/)
 - **Email** - [mailgun](https://www.mailgun.com/)
 - **Billing** - [Braintree](https://www.braintreepayments.com/)
 - **SMS/MMS** - [Twilio](https://www.twilio.com/)
 - **Error Logging** - [BugSnag](https://www.bugsnag.com/)
 - **Front-end** - [Bootstrap 3](http://getbootstrap.com/), [jQuery 2.1](https://jquery.com/), [FontAwesome 4.3](http://fontawesome.io/icons/)

##Feature Summary
The league management system has a relatively straight-forward mission. Nevertheless, there is a fair bit of functionality. This outline is mostly a place-holder for expanded feature documentation, but also serves the
purpose of providing a high-level overview of the app's functions.

 - **Player Management**
    - Account creation
    - public profile management
    - GRank Surveys - This is the league's custom attempt to classify player talent/skill
 - **League Management**
    - Creation and configuration
    - Registration and Payment
    - Draft List Generation
    - Draft Result Import
    - Complimentary Registrations
    - Cores and Pairs
  - **Games**
    - Schedule Import
    - Game Score Reporting
    - Game Spirit Score Reporting
    - Rain-out Notifications
    - Field Locations


