# Configuring IronSharp

### Option 1 - Specify the config explicitly when creating your client

```c#
IronMqRestClient ironMq = IronSharp.IronMQ.Client.New(
    token: "FE26F3RRum55845=", 
    projectId: "558455584555845",
    host: IronMqCloudHosts.RACKSPACE_ORD);
```

### Option 2 - Passing a config object
```c#
var config = new IronClientConfig
{
    Token = "FE26F3RRum55845=",
    ProjectId = "558455584555845",
};

IronMqRestClient ironMq = IronSharp.IronMQ.Client.New(config);
```

NOTE: IronMQ is the only product that supports different hosts.
* **Amazon US East (default)**
* Rackspace ORD (chicago)
* ~~Rackspace DFW (dallas-fort worth)~~