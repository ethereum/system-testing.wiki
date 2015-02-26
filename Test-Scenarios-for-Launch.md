
Tests are performed for Go, C++, and any other client which has interop w/current poc9 builds

Infrastructure requirements not currently available:
* [needed now] tests must be deployed across multiple regions (remove pinning instance launches to single region)
* [needed next week] ability to launch thousands of nodes (multiple nodes per instance is fine)
* [lowest priority] instances deployed behind NAT

Scenarios:
* continuous testing w/go while tweaking event/timing logic (expand on this)
 * disconnect node in favor of ingress connection when uptime < 60 seconds
* test with "random nodes" strategy
* test with "close nodes" strategy
* test with proposed connection strategy
* test with n/2 = random, n/2 = close strategy
* networkSplit([[nodeLeft,nodeRight],[...]])
 * kill connection between sets of nodes passed to function
* churn(x, y)
 * continuously quit x random nodes over y seconds

