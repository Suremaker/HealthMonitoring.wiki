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
* LastCheckUtc - the 