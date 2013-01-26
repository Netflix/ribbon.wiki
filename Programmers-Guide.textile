h2. Integration with Eureka

"Eureka":https://github.com/Netflix/eureka provides service discovery functionality and can be integrated with ribbon to provide dynamic list of servers. To use Eureka with ribbon, follow these steps:

* Include ribbon-eureka in your dependency
* Configure the load balancer to be DynamicServerListLoadBalancer or its sub class. This is true by default.
* Configure the ServerList to be 

