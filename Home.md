![Fe#](http://c577730.r99.cf2.rackcdn.com/images/FeSharp.png)

# IronSharp Wiki
* [Github Flavored Markdown](https://help.github.com/articles/github-flavored-markdown)
* [Wiki Markdown Reference](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

## Topics

### Core
* [Configuring IronSharp](wiki/Configuration)
  * [iron.json](wiki/iron_dot_json)
* [Serialization](wiki/Serialization)

### IronMQ
http://dev.iron.io/mq/reference/api/

### IronWorker
http://dev.iron.io/worker/reference/api/

### IronCache
http://dev.iron.io/cache/reference/api/

## Design

I designed IronSharp to be a .NET-esque version of the Ruby API client provided by Iron.io

Since most of the Iron.io examples are in Ruby, I tried to follow the same conventions and method names wherever it made sense.  However, since it is C#, the method names and property names are in Pascal Case instead of the Ruby-style method_names and property_names.

## Road Map - TODO List

- [x] Implement all HTTP Rest Client APIs
- [x] Publish Nuget packages
- [ ] Provide strong key signed assemblies in Nuget package
- [ ] Unit Tests
- [ ] More detailed examples
- [ ] Extra value serializers (MsgPack, ProtoBuf, etc...) 
- [ ] **Any other suggestions?**