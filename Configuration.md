# Configuring IronSharp

### Option 1 - Specify the config explicitly when creating your client

```c#
IronMqRestClient ironMq = IronSharp.IronMQ.Client.New(
    token: "Q-FE26F3RRum55845=", 
    projectId: "558455584555845",
    host: IronMqCloudHosts.RACKSPACE_ORD);
```

### Option 2 - Passing a config object
```c#
var config = new IronClientConfig
{
    Token = "Q-FE26F3RRum55845=",
    ProjectId = "558455584555845",
};

IronMqRestClient ironMq = IronSharp.IronMQ.Client.New(config);
```

### Option 3 - Using the Iron.json environment config model
```c#
IronMqRestClient ironMq = IronSharp.IronMQ.Client.New();
```
[How does the iron.json configuration work?](iron_dot_json)

### Option 4 - Using the Iron.json environment config model with an environment name
```c#
IronMqRestClient ironMq = IronSharp.IronMQ.Client.New("development");
```

**NOTE:** IronMQ is the only product that supports different hosts.
* **Amazon US East (default)**
* Rackspace ORD (chicago)
* ~~Rackspace DFW (dallas-fort worth)~~