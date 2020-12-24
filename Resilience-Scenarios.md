There is a list of unwanted scenarios that may happen during a test that may interrupt the test flow and/or invalidate its results.

1. Connection between the client and the server lost due to network failure.
2. The client crashed.
3. The workload crashed.
4. The server crashed.
5. Analyzer or PTDaemon issue occurred.
   * USB/network connection between a server and an analyzer lost.
   * Connection between a server and PTDaemon failed.
   * Analyzer switched off, unplugged, or crashed.

At a bare minimum, we should detect each of these scenarios, interrupt the test, and let the user know that the test is interrupted unexpectedly. A message "Test completed successfully" should not appear in a case of failure; it should be trustworthy.

Taking a step further, we may perform an attempt to recover from these situations if it is possible.
* **Reconnect** to the server in case of a connection failure; and resend messages that are lost.
* **Restart workload** and start power measurement again.
  It may be done either fully automatically (e.g. `--max-tries 5`) or manual (`--continue`).
* **Restart PTDaemon** and reconnect to the analyzer.