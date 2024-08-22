# Test Plan
e2e testing with all components
## Cypress tests =
* Login and register tests when implemented.
* Error handling tests.
* Make the week and month test if there is 7 days and 30 days shown.
* Once more groups are added test the routing for them.

## Component tests =
testing for only one part of app
* Test when the Web Socket activates the data changes and is rendered.
* Test the sensor history buttons and forum including error handling.
* Room page testing updating when web-socket is pinged.
* Application needs to be loaded within 2 seconds.
* Error handling when tests fail.
* Fix RoomPage.test.jsx as its has a react is not defined error now.
["@babel/preset-react", {"runtime": "automatic"}]

## User tests
* Give the application to the user and observe and analyze their behavior to improve application.
* Test if the user can go to and see the last week of a specific sensor.
