A number of small services that together implement the overall system.  Popularized by Netflix.

Services must:
* be **autonomous**, i.e. built, deployed and run independently.
* be secure, i.e. handle authentication and authorisation
* have SLAs and respect them, e.g. 150ms max per call *in total, including call to any additional services*.
* assume any dependent services will fail or be unavailable, i.e. keep local cache and use the circuit-breaker pattern
* log




