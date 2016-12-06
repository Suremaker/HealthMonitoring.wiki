## HealthMonitoring SelfHost

The Health Monitoring can be configured in **HealthMonitoring.SelfHost.exe.config** file:

```xml
<connectionStrings>
  <add name="HealthMonitoring" providerName="MySql.Data.MySqlClient" connectionString="Server=localhost;Port=3306;Uid=root;Pwd=password;" />
</connectionStrings>
<appSettings>
  <add key="DatabaseName" value="healthmonitoring" />
  <add key="BaseUrl" value="http://localhost:9000/" />
  <add key="Dashboard.Title" value="Health Monitor" />
  <add key="Monitor.HealthCheckInterval" value="00:00:05" />
  <add key="Monitor.HealthyResponseTimeLimit" value="00:00:03" />
  <add key="Monitor.ShortTimeOut" value="00:00:04" />
  <add key="Monitor.FailureTimeOut" value="00:00:20" />
  <add key="Monitor.StatsHistoryMaxAge" value="7.00:00:00" />
  <add key="Throttling.http.json" value="10" />
  <add key="Throttling.http" value="10" />
</appSettings>
<accessConfiguration>
    <add key="MonitorId" value="00000000-0000-0000-0000-000000000000" />
    <add key="MonitorPassword" value="change_me" />
    <add key="AdminId" value="11111111-1111-1111-1111-111111111111" />
    <add key="AdminPassword" value="change me" />
</accessConfiguration>
```

The meaning of the config values is as follows:

Name|Meaning|Value if not specified
----|-------|----
HealthMonitoring|Connection string to the MySql database server|no default, required
DatabaseName|Database name for health monitoring|no default, required
BaseUrl|Base Url where Health Monitoring API will be exposed. To listen on all interfaces, use `http://*:9000/`|no default, required
Dashboard.Title|Title displayed on Health monitor Home and Dashboard page|Dashboard
Monitor.HealthCheckInterval|Time interval between health check|00:00:05
Monitor.HealthyResponseTimeLimit|Maximum time at which positive response would be mapped to `Healthy` status. A positive response that took longer time is mapped to `Unhealthy` |00:00:03
Monitor.ShortTimeOut|Time after which health check will be cancelled and mapped to `TimedOut`. It would happen only if previous status was `Healthy`,`NotRun`,`Offline` or `NotExists`|00:00:04
Monitor.FailureTimeOut|Time after which health check will be cancelled and mapped to `Faulty`.| 00:00:20
Monitor.StatsHistoryMaxAge|Maximum time to store the health history|7.00:00:00
Throttling.[MONITOR_TYPE]|Throttling specified for given monitor type, i.e. how many checks given monitor can do at the same time. If reached, others will wait for their turn|Unlimited for all monitor types
MonitorId and MonitorPassword|Basic authentication credentials of HealthMonitoring.Monitors service|no default, required
AdminId and AdminPassword|Administrative basic authentication credentials for API|no default, required

The current Health Monitoring configuration can be retrieved with API call: `GET http://localhost:9000/api/config`

## HealthMonitoring Monitors SelfHost

The Monitor process specific settings can be configured in **HealthMonitoring.Monitors.SelfHost.exe.config** file:

```xml
<appSettings>
  <add key="HealthMonitoringUrl" value="http://localhost:9000/" />
</appSettings>
<accessConfiguration>
  <add key="MonitorId" value="00000000-0000-0000-0000-000000000000" />
  <add key="MonitorPassword" value="change_me" />
</accessConfiguration>
```

Name|Meaning|Value if not specified
----|-------|----
HealthMonitoringUrl|URL where Health monitoring API is exposed at|no default, required
DataExchangeConfig.OutgoingQueueMaxCapacity|Maximum number of collected endpoint health statuses to be cached if it is not possible to send them to API. If limit reached, any new data will cause oldest to be removed from cache.|1024
DataExchangeConfig.ExchangeOutBucketSize|Maximum number of health statuses that is sent to API at given time.|64
DataExchangeConfig.UploadRetryInterval|Interval between upload retry as well as maximal time how long exchange bucket will be collected|00:00:05
DataExchangeConfig.EndpointChangeQueryInterval|Interval how often monitor will download endpoint definitions from API.|00:01:00
DataExchangeConfig.MonitorTag|Monitor tag used to monitor only endpoints with same monitor tag value.|if not specified, `default` value would be used.
MonitorId and MonitorPassword|Basic authentication credentials for HealthMonitor API. Should be the same as in HealthMonitoring.SelfHost.exe.config|no default, required

Please note that any monitor implementation specific settings have to be specified here as well, like Nsb licences or nsb rabbitmq connection strings.