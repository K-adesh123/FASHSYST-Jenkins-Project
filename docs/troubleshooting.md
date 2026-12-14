# Jenkins connectivity on Windows / WSL2

## 2026-12-10 — Local browser connection refused

**Environment:** Ubuntu 24.04 LTS on WSL2, OpenJDK 21, Jenkins LTS 2.580.3, Windows 10, VS Code.

**Symptom:** Jenkins was active and listening on port 8080. A curl request inside WSL received HTTP 403 (anonymous access denied), but Windows could not connect. A VS Code port mapping to 8081 also failed.

**Investigation:**

1. Checked the service with `systemctl is-active jenkins` and the socket with `sudo ss -ltnp 'sport = :8080'`.
2. Verified HTTP response from inside Ubuntu, then tested Windows TCP connectivity.
3. Ran a temporary Python HTTP server on native IPv4 loopback, port 8765, serving an empty directory. Windows Chrome received HTTP 200. Stopped the test server with Ctrl+C.
4. Compared the Jenkins IPv4-mapped IPv6 listener (`[::ffff:127.0.0.1]:8080`) with the native IPv4 Python listener. A similar WSL networking issue is documented in [Microsoft WSL issue #10997](https://github.com/microsoft/WSL/issues/10997).

**Resolution:** Applied a service drop-in via `sudo systemctl edit jenkins`, retaining the local-only binding:

```ini
[Service]
Environment="JENKINS_LISTEN_ADDRESS=127.0.0.1"
Environment="JAVA_OPTS=-Djava.awt.headless=true -Djava.net.preferIPv4Stack=true"
```

Reloaded systemd, restarted Jenkins and verified the native IPv4 listener. Windows Chrome successfully displayed the Unlock Jenkins page at `http://127.0.0.1:8080`.

**Outcome:** Local connectivity restored without opening firewall ports, exposing Jenkins publicly, reinstalling Jenkins, or provisioning additional AWS infrastructure. The initial setup wizard is the next milestone. The Java socket behavior is the leading explanation supported by the experiment; exact underlying WSL defect was not independently reproduced.

**Lesson:** Isolate application health, socket binding, transport connectivity and client access before making configuration changes.
