## Processes & Workflows
* Mail__c.workflow-meta.xml
  * Mail Lost

## Reason & Solution
The delivery process is described by the stages an email goes through from the moment a new email is created until it is finally delivered. During this process, the mail can suffer a loss, which represents an incomplete delivery process and can also generate losses for the organization. For this reason, it was necessary to notify the designated person about the loss that occurred,  process it was decided to create a workflow rule that allows sending an alert by email in case any mail is lost.

The workflow rule consists of evaluating a criteria when a new record is created, edited or it's any time it's edited to subsequently meet criteria to give way to a designated action that can be an email alert.
For this application a workflow rule was created that evaluates in each stage update of an email that the new stage is "Lost". When this happens, the system generates an email alert that is sent to the owner of the mail piece (customer), notifying him of the loss.