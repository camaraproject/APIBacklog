# MobileCallRouting API Proposal

### API family name

**MobileCallRouting**

### API family owner

**Individual contributor:** proposal submitted by an individual contributor; no company sponsor or operator owner has been confirmed.

### API summary

MobileCallRouting proposes a standardized, customer-facing northbound API through which an authorized business customer can configure operator-hosted routing groups for inbound calls to a business service number. Calls are distributed to a set of employees' mobile telephone numbers, allowing the business to use employees' existing mobile subscriptions as destinations without requiring each employee to use a separate fixed desk-phone extension.

The operator remains responsible for the underlying voice service, number/service authorization, routing execution and applicable network policy. The API abstracts those operator capabilities behind a consistent interface.

Illustrative business cases:

1. **Small business shared number:** configure a business number to ring several employees' mobile phones simultaneously, with a configurable timeout and fallback destination.
2. **Sequential or rotating distribution:** distribute inbound calls across a group of mobile members using a sequential or round-robin strategy, where supported by the operator.
3. **CCaaS integration:** allow a CCaaS provider to provision or update operator-hosted mobile routing groups while retaining its own CRM, agent desktop, workforce management and reporting functions.

The proposal is intended to cover both mobile-native business use and integration with CCaaS platforms. It is not intended to replace a full CCaaS, PBX or contact-centre platform.

Candidate capabilities for discussion include:

- Create, retrieve, update and delete a routing group associated with an authorized business service number.
- Add, remove and manage mobile-number members of a routing group.
- Configure supported distribution strategies, such as simultaneous ringing, sequential ringing and round-robin.
- Configure ring timeout, no-answer handling, overflow/fallback destinations and time schedules.
- Retrieve member or group availability information only where the operator can expose it consistently.
- Consider call lifecycle notifications and basic routing statistics as a separate or subsequent Service API capability, subject to scope and feasibility review.

The exact resource model, authorization model, policy constraints and supported strategies require working-group and operator input.

### CAMARA scope alignment

#### Northbound API type

- [ ] Service API
- [x] Service Management API

The primary proposal is a Service Management API because its central purpose is to let an authorized customer manage a network-hosted voice routing service and its configuration. If the working group considers call lifecycle events or call control to be part of the same API family, those capabilities should be assessed separately and may warrant a distinct Service API.

#### Scope fit with CAMARA

The proposal is intended to expose an operator-provided voice-service capability through a customer-facing northbound API. It abstracts the configuration of an operator-hosted routing service for a business telephone number and its mobile destinations.

This positioning is consistent in principle with the CAMARA Project Charter's distinction between in-scope customer-facing northbound Service and Service Management APIs and out-of-scope Operate APIs or east-west/federation/roaming APIs. The proposal does not define internal network operations or expose operator-internal configuration interfaces.

The API should expose business-level resources and policies (for example, routing groups, members and supported distribution strategies), while leaving implementation details to each operator. It must not prescribe direct configuration of IMS elements, SIP application servers, SBCs, media resources or other internal network components.

Final scope acceptance is for the CAMARA API Backlog Working Group and the relevant governance process.

#### Telco capability exposed

The underlying capability is operator-hosted inbound voice call routing for a business service number, including the association of the number with a set of mobile destinations and the application of supported routing policies.

Depending on operator implementation, this capability may be provided by IMS voice services, SIP application servers, hosted PBX or hunt-group platforms, enterprise voice platforms, and associated numbering, subscriber/service inventory and policy systems.

The northbound API would abstract these implementation differences and provide a consistent customer-facing management model.

#### Overlap with existing CAMARA APIs

The CAMARA API portfolio has been reviewed at a preliminary level. **Potential overlap and reuse need working-group assessment; no claim of zero overlap is made.**

- **Group Management API proposal (#288):** this is the closest area to examine. Generic group and member management concepts may be reusable. The distinction to assess is whether voice-specific routing policies, business-number association, timeout/fallback behavior and telephony execution belong in a dedicated voice-service API or can be modelled as extensions to a generic group-management capability.
- **ClickToDial:** its focus is initiating a call, whereas this proposal focuses on managing the distribution of inbound calls arriving at a business service number. The working group should confirm whether any shared call-related data models or authorization patterns are relevant.
- **WebRTC-related capabilities:** real-time communication/session capabilities may be complementary, but do not by themselves define operator-hosted management of inbound mobile hunt groups. Any overlap should be checked against the current CAMARA portfolio and active proposals.

The portfolio and related proposals should be rechecked by the API Backlog Working Group before the proposal is considered non-overlapping.

#### Explicit out-of-scope items for this proposal

- CRM, customer databases, lead management and sales workflows.
- Agent desktop, workforce management, supervisor dashboards and omnichannel contact-centre orchestration.
- Full PBX or CCaaS replacement, including general extension and tenant administration.
- Call recording, transcription, speech analytics and advanced contact-centre analytics.
- Billing, charging, invoicing and commercial product ordering.
- Internal IMS, SIP, SBC, media-server or routing-engine configuration and other operator Operate functions.
- East-west APIs, inter-operator federation, roaming and cross-network routing coordination.
- SIM/UICC management, SIM authentication and subscriber credential operations.
- Guaranteed exposure of presence or availability where the operator cannot provide a reliable and privacy-compliant signal.

#### Proposal owner declaration

- [ ] I confirm that this proposal has been reviewed against the current CAMARA Project Charter scope.

**Not checked:** the individual proposal submitter has not yet completed and confirmed the required owner review.

### Technical viability

The proposed service can be implemented by operators that already provide enterprise voice, hosted PBX, hunt-group or equivalent call-distribution capabilities. Plausible underlying components include:

- An operator voice service platform, such as an IMS application server or an equivalent hosted voice/PBX platform, capable of applying inbound routing policies.
- Numbering and service-inventory systems to associate an authorized business service number with a routing group.
- Subscriber or enterprise account systems to validate that the API client is authorized to manage the relevant service and destination members.
- An API exposure layer, including authentication, authorization, consent/administrative controls, policy enforcement, rate limiting and audit logging.
- Event infrastructure if asynchronous call lifecycle notifications are later included.

These are implementation options, not mandatory architecture requirements. The API should remain technology-agnostic and specify observable behavior, supported policies, error handling and lifecycle semantics rather than internal network topology.

The technical building blocks are established in enterprise telephony products and operator voice networks. However, the availability and consistency of the required northbound management interfaces, especially across different operator platforms, have not been validated for this proposal. Operator input is needed to assess portability, number ownership/authorization, destination eligibility, emergency-call implications, regulatory constraints, privacy, and service-specific limitations.

### Commercial viability

The proposal addresses capabilities already offered in the market under enterprise voice, hosted PBX, virtual hunt-group and contact-centre integration products. This suggests a recognizable business need and plausible operator-side implementation paths.

Potential users include small and medium-sized businesses, enterprises with distributed or mobile workforces, and CCaaS providers seeking to integrate with operator-hosted mobile voice services.

No specific operator product, commercial deployment, industrialized open-source implementation or committed buyer has been confirmed as supporting this proposal. Commercial demand, packaging, pricing and willingness of operators to expose these capabilities through a standardized API require validation with operators and prospective customers.

### YAML code available?

**NO.** No OpenAPI/YAML definition is available at this proposal stage.

### Validated in lab/productive environments?

**NO.** No lab or productive-network validation has been performed for this proposal.

### Validated with real customers?

**NO.** No real-customer evaluation has been performed or reported.

### Validated with operators?

**NO.** No operator validation or commitment has been obtained.

### Supporters in API Backlog Working Group

**To be completed by the API Backlog Working Group.** No supporting companies or maintainers are confirmed at this stage.