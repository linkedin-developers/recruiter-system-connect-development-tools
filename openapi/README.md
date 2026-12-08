# OpenAPI Specifications — Recruiter System Connect & CRM Connect

OpenAPI 3.0 specifications for the versioned **REST** Talent APIs used by
[Recruiter System Connect](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect) (RSC) and
[CRM Connect](https://learn.microsoft.com/linkedin/talent/crm-connect/crm-connect-overview) (CRM).
Use them to generate clients, import requests into Postman, or validate payloads while migrating from REST.li to REST.

## Layout

```
openapi/<resource>/<version>/<resourceName>.yaml
```

`<version>` is the `LinkedIn-Version` header value (`YYYYMM`) that the spec describes. When a new version
ships, it is added as a sibling folder (for example `candidates/202612/`). Earlier versions remain for reference.

## Specifications by program

| Resource | Spec | RSC | CRM | API reference | REST.li → REST migration guide |
| --- | --- | :-: | :-: | --- | --- |
| Job requisitions | [202611](job-requisitions/202611/jobRequisitions.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-job-requisitions?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/job-requisitions?view=li-lts-2026-11) |
| Job requisition stages | [202611](job-requisition-stages/202611/jobRequisitionStages.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-job-requisition-stages?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/job-requisition-stages?view=li-lts-2026-11) |
| Candidates | [202611](candidates/202611/candidates.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-candidates?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/candidates?view=li-lts-2026-11) |
| Applications | [202611](applications/202611/applications.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-applications?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/applications?view=li-lts-2026-11) |
| Application stages | [202611](application-stages/202611/applicationStages.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-application-stages?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/application-stages?view=li-lts-2026-11) |
| Exported candidates | [202611](exported-candidates/202611/exportedCandidates.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect/retrieve-exported-candidates?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/exported-candidates?view=li-lts-2026-11) |
| Purged exported candidates | [202611](purged-exported-candidates/202611/purgedExportedCandidates.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect/retrieve-exported-candidates?view=li-lts-2026-11#retrieving-closed-candidate-profiles) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/recruiter-system-connect/purged-exported-candidates?view=li-lts-2026-11) |
| Seats | [202611](seats-v2/202611/seatsV2.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect/recruiter-prospect-interactions/recruiter-seatholders?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/seats-v2?view=li-lts-2026-11) |
| Integrations | [202611](integrations/202611/integrations.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/integrations-api?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/integrations?view=li-lts-2026-11) |
| Integration configurations | [202611](integration-configurations/202611/integrationConfigurations.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/integration-configurations-api?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/integration-configurations?view=li-lts-2026-11) |
| InMail stub profiles | [202611](mail-stubs/202611/mailStubs.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/mail-stubs?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/mail-stubs?view=li-lts-2026-11) |
| Entity ACL assignees | [202611](entity-acl-assignees/202611/entityAclAssignees.yaml) | ✓ | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-acls?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/shared/entity-acl-assignees?view=li-lts-2026-11) |
| Candidate notes | [202611](candidate-notes/202611/candidateNotes.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-candidate-notes?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/recruiter-system-connect/candidate-notes?view=li-lts-2026-11) |
| Application notes | [202611](application-notes/202611/applicationNotes.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-application-notes?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/recruiter-system-connect/application-notes?view=li-lts-2026-11) |
| Application interview feedbacks | [202611](application-interview-feedbacks/202611/applicationInterviewFeedbacks.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/sync-application-interview-feedback?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/recruiter-system-connect/application-interview-feedbacks?view=li-lts-2026-11) |
| Attachments | [202611](attachments/202611/attachments.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/upload-sync-documents?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/recruiter-system-connect/attachments?view=li-lts-2026-11) |
| Exported application evaluations | [202611](exported-application-evaluation/202611/exportedApplicationEvaluation.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect/retrieve-application-evaluation/exported-application-evaluation?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/recruiter-system-connect/exported-application-evaluation?view=li-lts-2026-11) |
| Exported application stages | [202611](exported-application-stages/202611/exportedApplicationStages.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect/retrieve-exported-application-stages?view=li-lts-2026-11) | New in REST; no migration needed |
| Conversation events | [202611](conversation-events/202611/conversationEvents.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect/recruiter-prospect-interactions/inmail-history?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/middleware-platform/migrations/conversation-events?view=li-lts-2026-11) |
| Resume upload URLs | [202611](hire-media-url/202611/hireMediaUrl.yaml) | ✓ |  | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/hire-media-url?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/middleware-platform/migrations/hire-media-url?view=li-lts-2026-11) |
| Pipelines | [202611](pipelines/202611/pipelines.yaml) |  | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/pipelines?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/crm-connect/pipelines?view=li-lts-2026-11) |
| Pipeline stages | [202611](pipeline-stages/202611/pipelineStages.yaml) |  | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/crm-connect/sync-crm-pipeline-stages?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/crm-connect/pipeline-stages?view=li-lts-2026-11) |
| Candidate pipelines | [202611](candidate-pipelines/202611/candidatePipelines.yaml) |  | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/crm-connect/sync-crm-candidate-pipelines?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/crm-connect/candidate-pipelines?view=li-lts-2026-11) |
| Candidate pipeline stages | [202611](candidate-pipeline-stages/202611/candidatePipelineStages.yaml) |  | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/crm-connect/sync-crm-candidate-pipeline-stages?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/crm-connect/candidate-pipeline-stages?view=li-lts-2026-11) |
| Interactions | [202611](interactions/202611/interactions.yaml) |  | ✓ | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/interactions?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/migrations/crm-connect/interactions?view=li-lts-2026-11) |

### Developer application management (both programs)

| Resource | Spec | API reference | Migration guide |
| --- | --- | --- | --- |
| Application secret management | [202611](developer-applications-security/202611/developerApplicationsSecurity.yaml) | [Reference](https://learn.microsoft.com/linkedin/talent/middleware-platform/application-secret-management?view=li-lts-2026-11) | [Guide](https://learn.microsoft.com/linkedin/talent/middleware-platform/migrations/developer-applications-security?view=li-lts-2026-11) |

## Using the specs

- **Base URL:** `https://api.linkedin.com`
- **Headers:** send `LinkedIn-Version: <YYYYMM>` matching the spec folder, plus `Authorization: Bearer <access token>`.
  Data APIs use the customer (child) application's token. Application secret management uses the partner (parent)
  application's token. See the program documentation for how to get tokens.
- **Postman:** choose **Import**, then select a `.yaml` file. Postman generates a collection from the spec.
- **Code generation:** any OpenAPI 3.0 tool (for example, OpenAPI Generator) can generate client models from these files.

The specs describe request and response contracts only. Program onboarding, permissions, and certification
requirements are covered in the [Recruiter System Connect](https://learn.microsoft.com/linkedin/talent/recruiter-system-connect)
and [CRM Connect](https://learn.microsoft.com/linkedin/talent/crm-connect/crm-connect-overview) documentation.
If a spec and the documentation disagree, follow the documentation.

Use of these files is subject to the [License Agreement](../License.pdf).
