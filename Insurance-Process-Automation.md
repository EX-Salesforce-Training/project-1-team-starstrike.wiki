### Components
* Insurance Process (Process Builder)
* Automatic Insurance (Approval Process)
* Standard Insurance (Approval Process)
* Premium Insurance (Approval Process)
* Email Alerts

## Overview
When a mail has been created and updated to meet criteria, the process builder will then call upon the assigned Approval Processes. In order to fall under the insurance category, a mail record needs both an insurance value and a checked Insured? value. The combination of the two will lead to the execution of Approval Processes. Upon appraisal of the specific mail record, the Payout Status on the mail record will either be marked Approved or Rejected, depending on the decisions of the approvers assigned to the process.

These Approval Processes are split into three processes. The first is called Automatic Insurance, where packages with an insured value below $100 will be approved automatically. The second, Standard Insurance applies to packages above $100 but below $1000, which will require only one approval from the assigned queue. The last, Premium Insurance, applies to packages with a value over $1000 and will require unanimous approval from all members of the queue to be approved.