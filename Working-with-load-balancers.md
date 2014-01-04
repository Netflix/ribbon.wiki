##  Overview

Ribbon provides software load balancers to communicate with cluster of servers. The load balancers provide the following basic functionalities:

* Supply the public DNS name or IP of individual servers to communication client
* Rotate among a list of servers according to certain logic

Certain load balancers can also provide advanced features like

* Establishing affinity between clients and servers by dividing them into zones (like racks in a data center) and favor servers in the same zone to reduce latency
* Keeping statistics of servers and avoid servers with high latency or frequent failures
* Keeping statistics of zones and avoid zones that might be in outage

## Components of load balancer

* Rule - a logic component to determine which server to return from a list
* Ping - a component running in background to ensure liveness of servers
* Server list - this can be static or dynamic. If it is dynamic (as used by `DynamicServerListLoadBalancer`), a background thread will refresh and filter the list at certain interval

These components can be either set programmatically or be part of client configuration properties and created via reflection. These are the related properties names (should be prefixed by `<clientName>.<nameSpace>.` in the property file):

```
NFLoadBalancerClassName
NFLoadBalancerRuleClassName
NFLoadBalancerPingClassName
NIWSServerListClassName
NIWSServerListFilterClassName
```

## Common rules

### RoundRobinRule

This rule simply choose servers by round robin. It is often used as the default rule or fallback of more advanced rules.

### AvailabilityFilteringRule

This rule will skip servers that are deemed "circuit tripped".

By default, an instance is circuit tripped if the RestClient fails to make a connection to it for the last three times. Once an instance is circuit tripped, it will remain in this state for 30 seconds before the circuit is deemed as closed again. However, if it continues to fail connections, it will become "circuit tripped" again and the wait time for it to become "circuit closed" will increase exponentially to the number of consecutive failures. 

