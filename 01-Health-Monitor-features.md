# Introduction

In the scenario where company has a bigger eco-system (like SOA or Microservice Architecture) consisting of many components/endpoints, it is important to have an ability to see at first glance which endpoints are causing issues and which are working fine. 

It is also common that endpoints are usually of different type like APIs, windows services using messaging transport, services that are made by the company (so they can be changed to integrate with other tools) as well as 3rd party ones that cannot be modified.

Health Monitor service is designed to offer monitoring for such environments.

# Features

Health Monitor offers a following features:
* unified **endpoint monitoring** capability,
* **endpoint registration** with grouping and tagging capability,
* **web page** with dashboard, allowing to see the current state of monitored endpoints,
* self describing **Web API** for registering and managing endpoints that should be monitored,
* set of **monitor plugins** allowing to monitor endpoints health via various protocols.

## Endpoint monitoring

### Endpoint definition

The concept of endpoint in Health Monitor consists of two parts:
* the endpoint identity,
* the endpoint metadata.

The **endpoint identity**, uniquely identifies the endpoint in Health Monitor, and it consist of `Address` and `MonitorType` element, for example:
* Address: `http://google.com`, MonitorType: `http`
* Address: `my_service_queue@server01`, MonitorType: `nsb5.msmq`

as well as associated by Health Monitor 'Id' element of GUID type.

The **endpoint metadata** allows to describe the endpoint with some additional information that is used for display, group or filter:
* **Group** - a logical group where endpoint belongs to (an example could be 'Pricing'),
* **Name** - an endpoint name suggesting what endpoint is doing within the group (like 'API', 'Service', 'LoadBalancer', etc.),
* **Tags** - a list of short tags that can be used for further filtering (it can be owning team initials etc.).

### Endpoint health

For each monitored endpoint, a following data is collected by Health Monitor:
* Status - an endpoint health status (described below),
* LastCheckUtc - time when endpoint was checked last time (UTC),
* LastResponseTime - the endpoint response time, collected on last check,
* Details - a key-value pair dictionary of details collected on last check (it may be the details returned by endpoint if given monitor type supports it or error details)

### Endpoint health status

The monitored endpoint can have one of the following statuses:
* `notrun` - endpoint is registered in Health Monitor but it's health has not been checked yet,
* `healthy` - endpoint is working and does it well :),
* `unhealthy` - endpoint is working but it faces issues such as long response time,
* `faulty` - it is not possible to contact the endpoint or endpoint is malfunctioned,
* `timedout` - it was not possible to retrieve endpoint status on time (the next time Health Monitor will try to retrieve the status, the timeout would be extended, but when timeout again, the status would be changed to `faulty`),
* `notexists` - Health Monitor tried to check the health of the endpoint, but it does not exists,
* `offline` - endpoint is offline.

### Endpoint monitoring

The endpoint health check is performed periodically (with configurable time intervals).
Each time the health is checked, a data described in [Endpoint health](#Endpoint health) section is collected.

The health monitor has configured timeouts for health retrieval:
* ShortTimeOut
* FailureTimeOut

For the endpoints that was not causing timeouts, the `ShortTimeOut` timeout would be used first, and if reached, the health status of the endpoint would be changed to `timedout`, indicating that something potentially bad is happening with the endpoint.

The next time the endpoint would be checked a `FailureTimeOut` timeout would be used, and if endpoint would manage to response within that time, it's status would be set to `unhealthy` or `healthy` (depending on the response time). If endpoint will not manage to respond, the `faulty` status would be reported after the `FailureTimeOut`.

The `FailureTimeOut` timeout would be used for the consecutive checks as well, unless `healthy` status is reported - in such situation `ShortTimeOut` would be used for the next checks.