### Components
* TrackAndCommentCasesController.page
* TrackAndCommentCasesController.cls

## Overview
The Visualforce page and the Apex controller work together to give the user the ability to see all open cases. These cases or tickets display the Case Number, Status, Reason, Subject, and most recent comment entered on that specific ticket. The page also gives the user the ability to check-mark which cases to add a new comment to and, upon clicking the **Add New Comment** button, text boxes will appear, allowing the users to enter comments. Once **Save New Comments** is clicked, the page will re-render and display the newest entered comments.

The Apex controller consists of a Wrapper class that contains necessary information such as the case, a String version of the comment body, and a Boolean value for whether or not the case was chosen to add a new comment. Following a save action, the controller will make another SOQL query to pull the latest comment body and store it into the wrapper String comment variable for display on the Visualforce page.