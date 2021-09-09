These are the release notes for the DK Hostmaster DAS Service, they are added here to support the service specification to which they are related.

Historic releases will not be added at this time.
 
# Release 2.0.0

- The are no changes to the protocol specified, only internal implementation as the service has been altered to adhere to the new process for waiting list handling. The new process addresses an old issue with timing, which have been very hard to reproduce, where the status indicating and offering on waiting list would not be correct. With the new process domain names are removed from the zone and the WHOIS data base as domain objects, providing a more clean cut and implementation leaving no room for this kind of errors. See [DAS Service Specification 2.0](https://github.com/DK-Hostmaster/das-service-specification/tree/2.0)

