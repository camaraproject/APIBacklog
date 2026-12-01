# API Scope Enhancement - Devices in Area Query

## API name

[Device Location](https://github.com/camaraproject/DeviceLocation).

## Scope Enhancement owner

LINKS Foundation.

## Scope Enhancement summary

Enable applications to identify which devices from a known set of authorized devices were detected in a geographical area during a specified time interval, without querying each device individually. The response would return the identifiers of the matching authorized devices.

Example use cases:
- **Fleet management:** identify which connected vehicles were detected in a specific area during a given period.
- **Managed IoT:** identify which authorized connected assets were detected within an operational area.

## CAMARA scope alignment

### Northbound API type

- [x] Service API
- [ ] Service Management API

### Scope fit with CAMARA

The proposal exposes a location-related capability to applications through a customer-facing northbound Service API, consistent with the [CAMARA Project Charter](https://github.com/camaraproject/Governance/blob/main/ProjectCharter.md).

### Telco capability exposed

An area- and time-based query over device-location information available through the network or supporting location services, limited to devices the application is authorized to access.

### Overlap with existing CAMARA APIs

- [ ] The CAMARA API portfolio has been reviewed, and it has been confirmed that there is no overlap.

No directly equivalent capability has been identified among the related APIs reviewed: **RegionDeviceCount** returns aggregated counts, **DeviceVisitLocation** concerns a specified device, and **Geofencing Subscriptions** provides event notifications. Portfolio alignment remains subject to CAMARA review.

## Scope change justification

### Why backlog validation is required

The proposal extends device-centric location capabilities with an area-based query that can return identifiers of multiple authorized devices.

### Impact on the existing API scope

This would enhance the Device Location scope without changing existing device-specific operations. Whether the functionality belongs in an existing API or a related API can be discussed with the Sub-Project maintainers.

### Explicit out-of-scope items for this enhancement

- Identifying or disclosing devices outside the authorized set.
- Defining a new general-purpose group-management or authorization system.
- Geofencing event subscriptions, addressed by a separate proposal.

## Technical viability

An initial implementation was developed and tested in the ENVELOPE Italian trial site, using an outdoor private 5G SA network with real smartphones and on-board units (OBUs).

In one of the use cases tested, a prototype of the proposed Devices in Area query was used to identify the vehicles located near a road accident.

The geographical area was not predefined, but was dynamically determined based on the location of the accident. More specifically, the query defined a circular area centered on the accident location, with a radius corresponding to the relevance distance of the event.

The location observations were provided directly by the involved devices. A position service on each device provides the GNSS position to a network service that exposes it through APIs inspired by the MEC Location API. The Devices in Area enabler consumes these APIs for retrieving the position information. This approach was chosen to obtain sufficiently accurate location information while relying on positioning data voluntarily shared by the participating users.

The query also specified a past time interval, defined based on when the accident occurred, to identify which devices were present in the affected area during that time period.
The current ENVELOPE specification supports queries over past time intervals by allowing the application to specify the start and end times of the requested interval. The API specification does not define a fixed limit on how far back in time a query can go. The actual availability of historical location information depends on how long the underlying Devices in Area enabler retains the collected device location observations.

Both the accident location and its occurrence time were obtained from the information contained in a C-ITS/V2X Decentralized Environmental Notification Message (DENM) that was broadcast when the accident occurred.


The proposed API assumes that a device group management mechanism is available for managing groups of devices associated with an application, together with the necessary authorization and consent mechanisms.

As an example, a fleet management application managing a fleet of 100 connected vehicles would first use this mechanism to create and maintain a group containing the vehicles belonging to its fleet. The application would then use the proposed Devices in Area query to identify which vehicles from this group were detected within a specified geographical area and time interval. The API provider would retrieve the devices associated with the group and verify the necessary location access permissions. For example, if 15 of the 100 authorized vehicles were detected within the requested area, the query would return their identifiers, allowing the fleet management application to identify the corresponding vehicles.

The identifiers returned by the query should be consistent with those used by the device group management mechanism, or allow the application to associate them with the corresponding devices. Possible identifiers could include network-related or application-specific device identifiers, depending on the adopted identification mechanism. In the ENVELOPE prototype, the identifiers returned by the query were the IP addresses of the devices. 

The proposed group management integration and CAMARA-aligned multi-device authorization and consent mechanisms were not implemented in the ENVELOPE research prototype.

## Commercial viability

The ENVELOPE implementation is a research prototype. Commercial availability of this specific functionality has not been established. Availability of production-grade location services and suitable authorization mechanisms for commercial deployments remains to be assessed.

## YAML code available?

Yes, a draft OpenAPI specification is available for discussion. It is not yet a final CAMARA-compliant specification.

## Validated in lab/productive environments?

Yes, in a research testbed. Tested on the ENVELOPE outdoor private 5G SA network with real devices; not validated in a commercial production network.

## Validated with real customers?

No commercial customer validation claimed. Evaluations involved participants in the ENVELOPE project.

## Validated with operators?

No operator-specific validation confirmed for the proposed API.

## Supporters in API Backlog Working Group
