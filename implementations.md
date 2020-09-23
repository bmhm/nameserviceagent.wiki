The following name resolving implementations are being shipped with the agent:

* [DefaultSequentialReachableNameService](DefaultSequentialReachableNameService)
  Uses the default mechanism from java, which is usually using system’s DNS service.
  Will additionally try to connect to each IP and return only those which are available.
* [AlwaysLocalhostLoopbackNameService](AlwaysLocalhostLoopbackNameService)
  Will resolve any host to 127.0.0.1 and any IP to "localhost".
* [RandomNameService](RandomNameService)
  Uses the default mechanism from java, which is usually using system’s DNS service.
  Returns a random IP from the IPs returned by your system’s DNS response.
*[ DnsOverHttpsNameService]( DnsOverHttpsNameService)
  TBD: tries to query a given IP for DNS-over-HTTPS.