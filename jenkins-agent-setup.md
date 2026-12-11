# Jenkins Inbound Agent Setup -- Linux

## 1. Environment overview

Jenkins controller: - URL: `https://jenkins.d2-india.com` - Namespace:
`jenkins-ns` - Version: `2.580.3` - Connection method: Inbound agent
using WebSocket - TLS: Self-signed certificate

  Node            IP address    Jenkins user   Agent workspace              Executors
  --------------- ------------- -------------- -------------------------- -----------
  master-node     10.191.0.37   jenkins        `/var/lib/jenkins/agent`             2
  worker-node-1   10.191.0.38   jenkins        `/var/lib/jenkins/agent`             2
  worker-node-2   10.191.0.40   jenkins        `/home/jenkins/agent`                2

Java 21 is installed on all three machines.

## 2. Create permanent agents in Jenkins UI

For each machine:

1.  Open Jenkins.
2.  Navigate to **Manage Jenkins → Nodes**.
3.  Select **New Node**.
4.  Enter the node name and select **Permanent Agent**.
5.  Configure:

  Setting                 Value
  ----------------------- ----------------------------------------------------
  Number of executors     `2`
  Remote root directory   Machine-specific agent workspace
  Labels                  `linux` and the node name
  Usage                   Only build jobs with label expressions
  Launch method           Launch agents by connecting them to the controller

6.  Save the node.
7.  Open its page and retrieve its agent secret.

Each node has its own secret. Never reuse one node's secret on another
node.

## 3. Prepare agent workspace

For `master-node` and `worker-node-1`:

``` bash
sudo mkdir -p /var/lib/jenkins/agent
sudo chown jenkins:jenkins /var/lib/jenkins/agent
```

For `worker-node-2`:

``` bash
sudo mkdir -p /home/jenkins/agent
sudo chown jenkins:jenkins /home/jenkins/agent
```

## 4. Download Jenkins agent.jar

For `master-node` and `worker-node-1`:

``` bash
sudo curl -k -fL \
https://jenkins.d2-india.com/jnlpJars/agent.jar \
-o /var/lib/jenkins/agent/agent.jar

sudo chown jenkins:jenkins /var/lib/jenkins/agent/agent.jar
```

For `worker-node-2`:

``` bash
sudo curl -k -fL \
https://jenkins.d2-india.com/jnlpJars/agent.jar \
-o /home/jenkins/agent/agent.jar

sudo chown jenkins:jenkins /home/jenkins/agent/agent.jar
```

The `-k` option was used for the initial download because the Jenkins
certificate is self-signed. The agent connection itself uses a
truststore.

## 5. Configure TLS certificate trust

The public Jenkins TLS certificate (`d2-tls.crt`) was copied to each
agent machine. Its SHA-256 fingerprint was verified against the
certificate served by Jenkins:

``` text
1D:01:2D:6E:60:AD:94:64:50:35:88:D1:96:5C:C1:E4:71:12:31:EE:7E:73:24:6F:38:B2:E3:29:65:29:56:EB
```

For `master-node` and `worker-node-1`:

``` bash
sudo -u jenkins keytool -importcert \
-alias jenkins-ingress \
-file /var/lib/jenkins/agent/d2-tls.crt \
-keystore /var/lib/jenkins/agent/jenkins-truststore.jks \
-storepass changeit \
-noprompt
```

For `worker-node-2`:

``` bash
sudo -u jenkins keytool -importcert \
-alias jenkins-ingress \
-file /home/jenkins/agent/d2-tls.crt \
-keystore /home/jenkins/agent/jenkins-truststore.jks \
-storepass changeit \
-noprompt
```

Verify the truststore:

``` bash
sudo -u jenkins keytool -list \
-keystore /path/to/jenkins-truststore.jks \
-storepass changeit
```

Expected entry: `jenkins-ingress, trustedCertEntry`.

If the alias already exists, do not import it again; verify the existing
entry.

## 6. Save agent secrets securely

Jenkins generates a unique secret for each permanent agent.

On `master-node` and `worker-node-1`:

``` bash
sudo -u jenkins vi /var/lib/jenkins/agent/secret-file
```

On `worker-node-2`:

``` bash
sudo -u jenkins vi /home/jenkins/agent/secret-file
```

Paste that node's own secret, save, and exit.

For `master-node` and `worker-node-1`:

``` bash
sudo chown jenkins:jenkins /var/lib/jenkins/agent/secret-file
sudo chmod 600 /var/lib/jenkins/agent/secret-file
```

For `worker-node-2`:

``` bash
sudo chown jenkins:jenkins /home/jenkins/agent/secret-file
sudo chmod 600 /home/jenkins/agent/secret-file
```

Security: - Never commit agent secrets to Git. - Never share agent
secrets in chat or logs. - Do not reuse secrets between nodes. -
Restrict the secret file to the Jenkins user.

## 7. Initial manual agent connection

Before configuring systemd, each agent was tested manually.

Example for `master-node`:

``` bash
sudo -u jenkins java \
-Djavax.net.ssl.trustStore=/var/lib/jenkins/agent/jenkins-truststore.jks \
-Djavax.net.ssl.trustStorePassword=changeit \
-jar /var/lib/jenkins/agent/agent.jar \
-url https://jenkins.d2-india.com/ \
-secret @/var/lib/jenkins/agent/secret-file \
-name master-node \
-webSocket \
-workDir /var/lib/jenkins/agent
```

For the other agents, the workspace and node name were changed
accordingly. The `@` prefix tells the agent to read the secret from the
file.

## 8. Network connectivity issue and resolution

During `master-node` setup, the agent reported:

``` text
java.net.NoRouteToHostException: No route to host
```

The hostname resolved to two addresses:

``` text
192.168.1.240
10.191.0.240
```

Testing showed that `192.168.1.240:443` was reachable, while
`10.191.0.240:443` was not reachable from `master-node`.

The `/etc/hosts` file contained `jenkins.d2-india.com` on both IP
entries. We removed only `jenkins.d2-india.com` from the `10.191.0.240`
entry and retained:

``` text
192.168.1.240 jenkins.d2-india.com
```

Verify with:

``` bash
getent hosts jenkins.d2-india.com
```

After correcting hostname resolution, `master-node` connected
successfully.

## 9. Configure systemd for persistent agent execution

Initially, agents were started in foreground terminal sessions. Closing
the terminal or SSH session could stop the process.

We configured a systemd service on each agent:

``` text
/etc/systemd/system/jenkins-agent.service
```

### 9.1 master-node service

``` ini
[Unit]
Description=Jenkins Inbound Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=jenkins
WorkingDirectory=/var/lib/jenkins/agent

ExecStart=/usr/bin/java \
-Djavax.net.ssl.trustStore=/var/lib/jenkins/agent/jenkins-truststore.jks \
-Djavax.net.ssl.trustStorePassword=changeit \
-jar /var/lib/jenkins/agent/agent.jar \
-url https://jenkins.d2-india.com/ \
-secret @/var/lib/jenkins/agent/secret-file \
-name master-node \
-webSocket \
-workDir /var/lib/jenkins/agent

Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 9.2 worker-node-1 service

``` ini
[Unit]
Description=Jenkins Inbound Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=jenkins
WorkingDirectory=/var/lib/jenkins/agent

ExecStart=/usr/bin/java \
-Djavax.net.ssl.trustStore=/var/lib/jenkins/agent/jenkins-truststore.jks \
-Djavax.net.ssl.trustStorePassword=changeit \
-jar /var/lib/jenkins/agent/agent.jar \
-url https://jenkins.d2-india.com/ \
-secret @/var/lib/jenkins/agent/secret-file \
-name worker-node-1 \
-webSocket \
-workDir /var/lib/jenkins/agent

Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 9.3 worker-node-2 service

``` ini
[Unit]
Description=Jenkins Inbound Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=jenkins
WorkingDirectory=/home/jenkins/agent

ExecStart=/usr/bin/java \
-Djavax.net.ssl.trustStore=/home/jenkins/agent/jenkins-truststore.jks \
-Djavax.net.ssl.trustStorePassword=changeit \
-jar /home/jenkins/agent/agent.jar \
-url https://jenkins.d2-india.com/ \
-secret @/home/jenkins/agent/secret-file \
-name worker-node-2 \
-webSocket \
-workDir /home/jenkins/agent

Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

## 10. Enable and start systemd service

After creating the appropriate service file on each machine, run:

``` bash
sudo systemctl daemon-reload
sudo systemctl enable --now jenkins-agent
```

Check status:

``` bash
sudo systemctl status jenkins-agent
```

Expected:

``` text
Active: active (running)
```

`enable` configures the service to start automatically at boot. `--now`
starts it immediately.

`Restart=always` and `RestartSec=10` tell systemd to restart the agent
process after it exits, with a 10-second delay.

## 11. Useful systemd commands

``` bash
# Check status
sudo systemctl status jenkins-agent

# Start
sudo systemctl start jenkins-agent

# Stop
sudo systemctl stop jenkins-agent

# Restart
sudo systemctl restart jenkins-agent

# Enable at boot
sudo systemctl enable jenkins-agent

# Disable at boot
sudo systemctl disable jenkins-agent

# View logs
sudo journalctl -u jenkins-agent

# Follow live logs
sudo journalctl -u jenkins-agent -f

# View last 50 log lines
sudo journalctl -u jenkins-agent -n 50

# Check whether enabled and active
sudo systemctl is-enabled jenkins-agent
sudo systemctl is-active jenkins-agent
```

Expected:

``` text
enabled
active
```

## 12. Final verification

In Jenkins UI, navigate to **Manage Jenkins → Nodes**.

  Node            Expected status
  --------------- -----------------
  master-node     Online
  worker-node-1   Online
  worker-node-2   Online

`active (running)` confirms the local process is running. Also verify
that the corresponding Jenkins node is **Online**.

## 13. Final architecture

``` text
                 Jenkins Controller
                 jenkins.d2-india.com
                         |
                    HTTPS / WSS
                         |
              Jenkins Inbound Agents
                         |
          +--------------+--------------+
          |              |              |
      master-node   worker-node-1   worker-node-2
       10.191.0.37   10.191.0.38     10.191.0.40
          |              |              |
       systemd         systemd         systemd
          |              |              |
       Java Agent     Java Agent     Java Agent
          |              |              |
       Executor 2     Executor 2     Executor 2
```

All three agents run as the Linux `jenkins` user and are managed by
systemd. They no longer depend on an open SSH terminal.

## 14. Security and operational notes

1.  The truststore password `changeit` was used during setup. Consider
    replacing it with a stronger locally managed password and updating
    the service files.
2.  Agent secrets are stored separately with restricted file
    permissions.
3.  The Jenkins TLS certificate is public; its private key must not be
    copied to agent machines.
4.  `Restart=always` cannot restore connectivity if the controller,
    network, DNS, or TLS is unavailable.
5.  The controller currently has two executors as configured. For a
    dedicated production controller, consider setting controller
    executors to zero and running builds on worker agents.

## 15. References

-   Jenkins inbound agent:
    https://github.com/jenkinsci/remoting/blob/master/docs/inbound-agent.md
-   Jenkins agents: https://www.jenkins.io/doc/book/using/using-agents/
-   Jenkins systemd services:
    https://www.jenkins.io/doc/book/system-administration/systemd-services/
