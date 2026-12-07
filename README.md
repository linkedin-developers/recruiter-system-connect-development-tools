# About the Recruiter System Connect Development Tools
This repository provides development tools for **Recruiter System Connect (RSC)** and **CRM Connect** integrations.

**Recruiter System Connect** synchronizes customers’ candidate information between your ATS and LinkedIn Recruiter. Below outlines what functionality is available with Recruiter System Connect:


*	Past Applicants Spotlight
*	in-ATS Indicator
*	1-Click Export
*	Enhanced Profile Widget
*	Retrieve inMail History
*	Retrieve Note History
*	Retrieve Stub Profiles after an inMail Response

To see Recruiter System Connect in action and to know the latest on the integrations please visit the [Recruiter System Connect Business Site](https://business.linkedin.com/talent-solutions/product-update/recruiting-and-candidate-search-tool#).

## Prerequisites
* Read [**Recruiter System Connect Documentation**](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect) or [**CRM Connect Documentation**](https://learn.microsoft.com/linkedin/talent/crm-connect/crm-connect-overview).
* In order to use the APIs provided in the postman collection or try out the sample applications you should join LinkedIn Talent Solutions Partner Program.
Click [here](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect#1-request-access) to find details on how to join LinkedIn Talent Solutions Partner Program.

> **_NOTE:_** All the development tools provided in this repository are owned by LinkedIn Corporation. By downloading or using the LinkedIn Development tools in this repository, you agree to be bound by the terms of the License Agreement. Please read the License document carefully for more details.

## Resource List
This repository provides development tools that help with `Recruiter System Connect` and `CRM Connect` integrations.

### OpenAPI Specifications
OpenAPI 3.0 specifications for the versioned REST APIs (`LinkedIn-Version: 202611`) are in the [`openapi`](openapi/README.md) folder. The folder README lists which specifications apply to RSC and to CRM Connect, and links each one to its REST.li to REST migration guide. You can import any specification directly into Postman or use it with OpenAPI code-generation tools.

### Postman Collection
Please find the postman collection for Recruiter System Connect APIs in the `postman-collection` folder. This collection uses the earlier REST.li APIs; for the versioned REST APIs, import the [OpenAPI specifications](openapi/README.md) into Postman instead. This will help developers to quickly test out APIs before development. Make sure to go over the `postman-collection/README.md` file to find instructions for using this collection.

### Sample Applications
Please find the sample HTML applications for below Recruiter System Connect Widgets:
- [ATS Integration Configuration Plugin](https://learn.microsoft.com/linkedin/talent/middleware-platform/customer-configuration#2-display-the-ats-integration-configuration-plugin)
- [Profile Plugin](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect/profile-plugin)

These are present in the `sample-applications` folder. These sample applications demonstrates how the ATS Integration Configuration & Profile Plugin of Recruiter System Connect will look like. You can also test them out before embedding them in your ATS website.
