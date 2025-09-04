# Frequently Asked Questions (FAQ) for Integrators

This page gathers the most frequent questions and answers to help integrators during the implementation of the Digital Referral Prescription web components and API.  
> Last update : 04/09/2025

---
## 📅 Authentication & Access
### Title: Confidential client
**Question:**  
Can authentication with Digital Referral Prescription works with a confidential client?

**Answer:**  
No, only Public Client is working in UHMEP integration (cfr. [Integration Guide](https://github.com/smals-belgium/shared-digital-referral-prescription/blob/master/UHMEP_Integration_guide_1.9.pdf)).
***

### Title: SSO
**Question:**  
is it possible to setup Single Sign-On (SSO) with the Web Application ?

**Answer:**  
No, SSO with the WebApp is not possible with the current web application (1.10.1). However this requirement under refinement with RIZIV/INAMI to provide this functionality.

***

### Title: M2M

**Question:**  
Is M2M authentication available for API & Web Components?

**Answer:**  
* No, M2M Authentication is not yet possible. 
* Requirement under refinement with RIZIV/INAMI to provide this functionality. 
* The Circle of Trust (COT) concept will be applied to organizations wishing to connect with the organization's certificate.

***


## 📅 Webapp & Web Components
### Title: Input parameters
**Question:**  
Will it be possible to send parameters (links) from our software to the web application? Is there any updated information on this?

**Answer:**  
* Using the web application only the SSIN can be send using the URL. 
* However, using the webComponent more parameter can be sent. [cfr.Web Component documentation](https://github.com/smals-belgium/shared-referral-prescription-webcomponent) 
* For information, the webapp was not developed for this use, which is why web components and API are available to allow more automated integration into your interface.

***

### Title: CSS
**Question:**  
Is the current Web Component CSS final?
**Answer:**  
Next version will include CSS fixes. Styles will evolve with new guidelines and UI style guide.

***

### Title: UI Action bars
**Question:**  
Could you confirm whether we are expected to implement the action bar (containing the relevant buttons) ourselves in each screen or if it will be handled directly within the WebComponents?

**Answer:**  
Patient bar (Name, First Name, ID) is not included, but action bar (cancel, duplicate, print, etc.) is included in web components.

***

### Title: Prescription "Prepare medication"
**Question:**  
In the WebApp, there is an 'under construction' icon under 'Prepare medication'. How should I interpret this?

**Answer:**  
This prescription is not usable in version 1. It will be hidden in the next release.
***

### Title: Initial _PrescriptionType_
**Question:**  
It is stated that the initialPrescriptionType field in the CreatePrescriptionInitialValues interface is optional. However, if we omit this field or provide only { "intent": "order" }, we receive the following error: "Failed to load prescription template".

**Answer:**  
The [GitHub readme](https://github.com/smals-belgium/shared-referral-prescription-webcomponent) has been updated with a list of currently available values ​​for Home Nursing Care prescription types.
New requirement under refinement: addition of the "Create" button" opening the "Prescription Template" modal to ease integration.
***

### Title: Prescription legal copy
**Question:**  
Is it possible to download a copy (PDF, Json) of a prescription created via WebComponents?

**Answer:**  
The [GitHub readme](https://github.com/smals-belgium/shared-referral-prescription-webcomponent) has been updated with a list of currently available values ​​for Home Nursing Care prescription types.
New requirement under refinement: addition of the "Create" button" opening the "Prescription Template" modal to ease integration.
***


## 📅 Project Information & Documentation
### Title: Differences between app & requirements
**Question:**  
There is a difference between the web application (1.10) and the DRP Business Requirements & Templates - Nursing Care document. What are we allowed to track? For example, diabetes education via the convention center. Regarding the frequency period, there are more options in the document (DRP Business Requirements & Templates - Nursing Care R1 V2) than in the web app. The requirements are included in the document, but cannot be found via the web app.

**Answer:**  
Some business requirements are not yet implemented in the webapp. The document is the reference until next releases.

***


### Title: Where to find project info about Registration test?
**Question:**  
Where can I find information about Digital Referral prescription Nursing Care Registration test ?  

**Answer:**  
You can find information on RIZIV INAMI Project sharepoint [Registration Testing](https://gcloudbelgium.sharepoint.com/:f:/r/teams/GRP-NIHDI-5RefPrescription-EXTERNALcommunication1/Shared%20Documents/Business%20Information/Detailed%20Information%20per%20Profession/Nursing%20care/Registration%20Testing?csf=1&web=1&e=nO161m)

Access is managed by RIZIV INAMI Product Owner (Maarten Cobbaert).

***

### Title: FHIR-A-THON features

**Question:**  
Could you describe the expected features and functionalities for the FHIR-A-THON? Will the prescription template management screen and patient search be included?

**Answer:**  
You can find information on RIZIV INAMI Project sharepoint [Registration Testing](https://gcloudbelgium.sharepoint.com/:f:/r/teams/GRP-NIHDI-5RefPrescription-EXTERNALcommunication1/Shared%20Documents/Business%20Information/Detailed%20Information%20per%20Profession/Nursing%20care/Registration%20Testing?csf=1&web=1&e=nO161m)

Access is managed by RIZIV INAMI Product Owner (Maarten Cobbaert).