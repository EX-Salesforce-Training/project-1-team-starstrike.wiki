### Components
* TrackingCode.page
* TrackingCodeController.cls
* TrackingCodeControllerTest.cls
* PublicTrackingCode.page
* PublicTrackingCodeController.cls
* PublicTrackingCodeControllerTest.cls

## Overview
The tracking code, located on the Home page of the community, allows external users to enter the tracking code, or unique ID, of a mail record. Once entered, the relevant information of the piece of mail will pop up: the Mail (Auto-Numbered) Name, the tracking code, and the current Delivery Status. 

Although the current implementation of this feature uses the PublicTrackingCode.page and the PublicTrackingCodeController.cls, in future sprints, the TrackingCode.page and the TrackingCodeController.cls will be used for external users that have logging in to the community, showing additional information about the address, while the PublicTrackingCode.page and PublicTrackingCodeController.cls will be used for public access, where a user will not necessarily have to log in just to get current Delivery Status. The only differences between the two different pages is the sharing, where TrackingCode operates in user context while PublicTrackingCode operates in system context, and the information showed, where TrackingCode displays Address information while PublicTrackingCode will not due to security reasons.