# At a glance

* Current test site:
  * https://nomad.ragtag.org (eventually will be only production, but is currently the main test site)
  * https://nomad-staging.ragtag.org
* Bug tracking:
  * https://github.com/RagtagOpen/nomad/issues
  * Sign up for an account and send Erin your github username for access
* Security testing:
  * Before performing any security testing please contact Erin

# Issue/Bug Writing

## Bugs...

Since this will be used for campaigns and contain user information, we have created labels to identify type of issues to flag:
* *privacy* - an issue disclosing user data, or putting user data at risk
* *confidential* - an issue disclosing information about Nomad or the campaign
* *security* - an issue to track a weakness or vulnerability in Nomad
* *bug* - a functional issue in the operations of Nomad
* *priority* - an issue that must be resolved prior to being used by a campaign and handling user information
* *enhancement* - a request to improve or add functionality to Nomad

Here is the template for reporting issues:

```
**Description**


**Steps**


**Actual Results**


**Expected Results**

```

It may be helpful to screen shot any issues that are seen.

Please include the environment: Operating system (version) and browser (version)



# Scope of Site

## Roles

Roles include:

* Unauthenticated user - this is a casual browser that is no logged in
* User - either a driver or rider
* Admin - Authenticated user that is an admin

# Tools

* Browser testing tools:
  * https://www.browserstack.com/
  * https://saucelabs.com/

## X-Code and Simulator

The following link may be beneficial: http://www.macinstruct.com/node/494

Depending on what version of X-Code you are using Simulator may have moved from [package contents] > Applications to [package contents] > Developer > Applications

If testing, the latitude/longitude that would get entered into custom location would be 37.8726 / -122.2747.

### Geolocation

If having issue in iOS Safari:

General > Privacy > Location Services > Safari > set to While Using the App
General > Safari > Clear history and web site data
NOTE: test was only performed on Safari, not Chrome