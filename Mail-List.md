### Components
* MailList.page
* MailListWrapperController.cls
* MailListWrapperControllerTest.cls

## Overview
Under the Mail tab of our community, a user, after logging in, will have access to their mail list. This page view will display a list of all mail owned by the user, displaying the tracking code (or unique ID), Delivery Status, and Address. While the first two values are pulled from the Mail object itself, the Address comes from the Contact-Address and Address relationships. 

The rendered page will display three main modes: Show All, Currently Shipping, and Past Deliveries/Lost. While the first mode is self-explanatory, the Currently Shipping and Past Deliveries/Lost buttons act as buckets for multiple picklist values. Currently Shipping will include all mail that has a Delivery Status of Information Received, Shipped, and In Transit. Past Deliveries/Lost will include all mail that has a Delivery Status of Lost or Delivered. In addition to these three main buttons, the user will have the option to filter the mail based on specific Delivery Status values.

The test class created for the controller and page creates test a test Contact, Address, and Contact-Address as well as three pieces of mail, each with different delivery statuses. The test class results in 100% code coverage.