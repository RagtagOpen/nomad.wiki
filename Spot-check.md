The following are spot checks to do on production (nomad.ragtag.org) before delivery.

As a reminder any user, destination, or carpool that is created on Production for these tests MUST be removed prior to delivery.

## Create a carpool
* Sign in with FB as a new user
* Edit and save profile changes
* create a car carpool

## Sign up for a carpool
* Sign in with Google as a new user
* Edit and save profile changes
* Find a car carpool
* Request a seat

## Carpool transaction
* Sign in with FB as a user [user1]
* Edit and save profile changes
* create a car carpool

* Sign in with Google as user [user2]
* Edit and save profile changes
* Find a car carpool
* Request a seat in recently created carpool

* User1 go to My Rides
* Verify user1 gets email for seat request from user2; ensure all info is correct
* Accept rider

* User2 go to My Rides
* Verify your ride section
* Verify user2 gets email from ragtag for being accepts; ensure all info is correct

* User1 make change to carpool
# Verify user2 gets email from ragtag for carpool change; ensure all info is correct

* User1 delete carpool
* Verify user2 gets email from ragtag for carpool being removed; ensure all info is correct

## Delete profile
* Sign in as User1
* Edit and save profile changes
* Navigate to Privacy and Terms
* Navigate to Profile
* Delete Profile

* Sign in as admin 
* Ensure the user1 does not exist in the admin list

## Intercom

* sign into intercom.io as user1
* user2 load nomad site and start a conversation
* user1 chat back to user2

## Google Analytics
* Ensure stats are being recorded for production in Google Analytics (UA-107712750-2)