
Tests are performed for Go, C++, and any other client which has interop w/current poc9 builds
* continuous testing w/go while tweaking event/timing logic (expand on this)
 * disconnect node in favor of ingress connection when uptime < 60 seconds
* test with "random nodes" strategy
* test with "close nodes" strategy
* test with proposed connection strategy
* test with n/2 = random, n/2 = close strategy