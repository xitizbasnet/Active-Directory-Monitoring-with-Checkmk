# Active Directory Monitoring with Checkmk

![Checkmk](https://img.shields.io/badge/Monitoring-Checkmk-blue)
![Windows Server](https://img.shields.io/badge/Platform-Windows_Server-0078D4)
![Active Directory](https://img.shields.io/badge/Directory-Active_Directory-red)
![Edition](https://img.shields.io/badge/Edition-Checkmk_Community-green)
![Level](https://img.shields.io/badge/Level-Beginner--Intermediate-brightgreen)

## 1. Introduction

Active Directory Domain Services (AD DS) is a critical part of a Windows enterprise environment. It provides centralized authentication, authorization, user management, computer management, and directory services.

If a Domain Controller experiences performance problems, stopped services, disk-space shortages, or authentication failures, users may experience login issues and interruptions to business operations.

**Checkmk** is an infrastructure monitoring platform that helps IT administrators monitor servers, services, applications, and network devices from a centralized interface.

In this project, we use Checkmk Raw Edition (Community Edition) and the Checkmk Windows Agent to monitor Active Directory servers.

### Project objectives

By completing this project, you will learn how to:

- Install Checkmk Raw Edition on a Linux monitoring server.
- Install the Checkmk Agent on Windows Domain Controllers.
- Add Active Directory servers to Checkmk.
- Discover and monitor Windows services.
- Monitor CPU, memory, disk, and system health.
- Collect selected Windows Event Log messages.
- Identify failed logon attempts and account lockouts.
- Configure monitoring thresholds and notifications.
- Build dashboards and monitoring views.

---

## 2. Architecture Overview

The architecture uses a central Checkmk monitoring server to collect and evaluate information from Windows Active Directory servers.

```text
                    IT Administrator
                           |
                           |
                    Web Browser
                           |
                           |
                 +-------------------+
                 |     Checkmk       |
                 |  Raw Edition      |
                 |                   |
                 | Monitoring Engine |
                 | Dashboards        |
                 | Notifications     |
                 +-------------------+
                           |
                           |
                    Checkmk Agent
                    Communication
                           |
              +------------+------------+
              |                         |
              v                         v
      +---------------+         +---------------+
      | AD DS Server 1|         | AD DS Server 2|
      |               |         |               |
      | Checkmk Agent |         | Checkmk Agent |
      |               |         |               |
      | CPU / Memory  |         | CPU / Memory  |
      | Disk Usage    |         | Disk Usage    |
      | AD Services   |         | AD Services   |
      | Event Logs    |         | Event Logs    |
      +---------------+         +---------------+
              |                         |
              +------------+------------+
                           |
                           v
                   Monitoring Results
                           |
                           v
                  Checkmk Views & Alerts
```

### How it works

1. The Checkmk Agent is installed on each Windows Domain Controller.
2. The agent collects information about the Windows operating system and configured monitoring checks.
3. Checkmk retrieves the agent data using its configured agent communication method.
4. Checkmk evaluates the collected information against monitoring rules and thresholds.
5. The monitoring interface displays host and service states.
6. Notifications can be generated when configured monitoring conditions are met.

Modern Checkmk agent installations support secure communication through the Agent Controller and TLS registration.

---

## 3. Lab Environment

The following example environment can be used for a small Active Directory lab.

| Component | Example Configuration |
|---|---|
| Monitoring Server | Ubuntu Server 24.04 |
| Monitoring Platform | Checkmk Raw Edition |
| Active Directory Server 1 | Windows Server 2022 |
| Active Directory Server 2 | Windows Server 2022 |
| Directory Service | Active Directory Domain Services |
| Monitoring Agent | Checkmk Windows Agent |
| Checkmk Server IP | 192.168.1.20 |
| AD DS Server 1 | 192.168.1.10 |
| AD DS Server 2 | 192.168.1.11 |

Replace the example IP addresses with the addresses used in your lab.

### Network requirements

| Source | Destination | Purpose |
|---|---|---|
| Administrator | Checkmk Server | Web interface |
| Checkmk Server | Windows Domain Controllers | Agent monitoring |
| Windows Domain Controllers | Checkmk Server | Agent Controller communication, if using the registered pull-mode setup |

The exact ports depend on the agent communication mode and Checkmk version. Review the official Checkmk port documentation and restrict firewall access to the required monitoring hosts.

---

## 4. Prerequisites

Before starting, make sure you have:

- An Ubuntu or other supported Linux server.
- Administrator access to the Linux monitoring server.
- Administrator access to Windows Domain Controllers.
- Active Directory Domain Services installed and operational.
- Network connectivity between Checkmk and the Windows servers.
- A supported Checkmk Raw Edition installation package.
- A compatible Checkmk Windows Agent.

**Important:** Use the same compatible Checkmk release for the server and agent. Check the official compatibility and installation documentation before deploying.

---

## 5. Install Checkmk Raw Edition

Checkmk Raw Edition is the community-supported, open-source edition of Checkmk.

### Step 1: Download Checkmk

Visit the official Checkmk download page:

https://checkmk.com/download

Select:

- Checkmk Community Edition (Raw Edition).
- Your Linux distribution.
- Your distribution version.
- The appropriate architecture.

Download the matching installation package.

### Step 2: Install Checkmk

For a Debian/Ubuntu package, use:

```bash
sudo apt update
sudo apt install ./check-mk-raw-<version>_0.<distribution>_amd64.deb
```

Replace the filename with the package you actually downloaded.

Verify the installation:

```bash
omd version
```

### Step 3: Create a monitoring site

Checkmk uses monitoring sites to organize its configuration and services.

Create a site named `mysite`:

```bash
sudo omd create mysite
```

During site creation, follow the displayed instructions to configure the administrator password.

The web interface administrator is commonly named:

```text
cmkadmin
```

This is not the same as `omdadmin`. The password is configured during site creation.

For automated or repeatable installation, Checkmk also supports supplying an administrator password with the `--admin-password` option. Avoid placing real passwords directly in shell history.

### Step 4: Start the Checkmk site

```bash
sudo omd start mysite
```

Check its status:

```bash
sudo omd status mysite
```

### Step 5: Access the Checkmk web interface

Open a browser:

```text
http://192.168.1.20/mysite
```

Log in using:

| Field | Value |
|---|---|
| Username | cmkadmin |
| Password | The password configured during site creation |

You should now be able to access the Checkmk monitoring interface.

---

## 6. Install the Checkmk Agent on Windows

The Checkmk Agent collects operating-system and service information from Windows servers.

Install the agent on every Domain Controller you want to monitor.

### Step 1: Download the Windows Agent

Log in to Checkmk and navigate to the Windows Agent download section.

In current Checkmk versions, this is available under the Setup area for agents.

Download the Windows agent package that matches your Checkmk server version.

### Step 2: Install the Windows Agent

Copy the MSI installer to the Windows Domain Controller.

Open PowerShell as Administrator and run:

```powershell
msiexec.exe /i "check-mk-agent-<version>-x64.msi" /quiet
```

Replace the filename with the actual downloaded installer.

### Step 3: Verify the agent service

Run:

```powershell
Get-Service checkmkservice
```

The service should be running.

### Step 4: Register the agent securely

For modern Checkmk installations, use the Agent Controller registration workflow.

The registration command is generated using your Checkmk site's agent registration instructions. Execute the generated command on the Windows server with the required administrative permissions.

Registration establishes the trusted relationship between the agent and the Checkmk server.

### Step 5: Verify communication

Use the Checkmk interface to run the host connection test after adding the Windows server.

A successful connection indicates that Checkmk can retrieve agent information.

**Security recommendation:** Prefer the registered, TLS-encrypted agent communication method rather than exposing an unauthenticated agent listener to untrusted networks.

---

## 7. Add Active Directory Servers to Checkmk

### Exercise 1: Add AD DS Servers and Discover Services

Once the Checkmk Agent is installed, add the Windows Domain Controller to the monitoring environment.

### Step 1: Open host configuration

In the Checkmk interface, navigate to:

```text
Setup > Hosts > Hosts
```

### Step 2: Add a new host

Click **Add host**.

Enter the following example information:

| Field | Example |
|---|---|
| Hostname | AD-DC-01 |
| IP Address | 192.168.1.10 |
| Folder | Windows Servers |
| Monitoring | Checkmk Agent |

Save the host configuration.

### Step 3: Run service discovery

Select the newly created host and choose:

```text
Save & run service discovery
```

Checkmk will retrieve the agent data and identify available monitoring services.

Examples may include:

- CPU utilization.
- Memory utilization.
- Filesystems.
- Network interfaces.
- Windows system information.
- Discovered Windows services.
- Additional agent-provided checks.

### Step 4: Accept discovered services

Review the discovered services.

For a new host, use **Accept all** when the discovered services are appropriate for your monitoring requirements.

### Step 5: Activate pending changes

Click the pending changes indicator and select:

```text
Activate pending changes
```

This is essential. Saving a host or service configuration does not automatically apply it to the active monitoring environment.

**Expected result:**

The AD DS server should appear in the monitoring interface with its discovered services.

Repeat these steps for additional Domain Controllers.

---

## 8. Monitor Critical Active Directory Services

### Exercise 2: Monitor Windows Services Required by AD DS

Monitoring CPU and memory is not enough. Active Directory depends on several Windows services.

Some important services include:

| Service | Purpose |
|---|---|
| NTDS | Active Directory Domain Services |
| Netlogon | Domain authentication and secure channel operations |
| KDC | Kerberos authentication |
| DNS | Name resolution |
| DFSR | SYSVOL replication, where configured |
| ADWS | Active Directory Web Services |

### Step 1: Review discovered Windows services

Open the AD DS host in Checkmk and review the discovered services.

Checkmk does not automatically monitor every Windows service just because the agent is installed. Administrators must decide which services are important.

### Step 2: Configure service monitoring

Use the appropriate Windows service monitoring rule in Checkmk to select the services that should be monitored.

For example, configure checks for:

- NTDS
- Netlogon
- KDC
- DNS
- DFSR
- ADWS

The exact rule name and available options can vary by Checkmk version.

### Step 3: Apply the configuration

Save the rule and activate pending changes.

Run service discovery again if new services need to be incorporated.

**Expected result:**

The selected Active Directory services should appear as individual monitoring services.

If a critical service stops, Checkmk should report the corresponding service as a problem.

---

## 9. Monitor Windows Security Event Logs

### Exercise 3: Monitor Logon Events and Account Security

Windows Security Event Logs contain information about authentication, account management, and security-related activity.

Some useful Windows Security Event IDs are:

| Event ID | Description | Monitoring Purpose |
|---:|---|---|
| 4624 | Successful logon | Authentication auditing |
| 4625 | Failed logon | Identify repeated authentication failures |
| 4634 | Account logoff | Session auditing |
| 4648 | Logon using explicit credentials | Credential-use auditing |
| 4720 | User account created | Account management |
| 4722 | User account enabled | Account management |
| 4724 | Password reset attempt | Password administration |
| 4740 | User account locked out | Account lockout investigation |
| 4767 | User account unlocked | Account management |
| 4771 | Kerberos pre-authentication failed | Kerberos authentication investigation |
| 4776 | Credential validation | NTLM authentication investigation |

### Important distinction: Events and monitoring states

Checkmk is primarily a monitoring platform. It evaluates collected information and displays monitoring states such as:

- OK
- WARN
- CRIT
- UNKNOWN

A Windows Event Log entry is an event, not automatically a monitoring metric.

For example, Event ID 4625 indicates a failed logon. Checkmk can collect and classify selected log messages, but this is different from providing a full SIEM platform with advanced security correlation and investigation.

### Step 1: Understand Windows Event Log monitoring

The Windows agent includes functionality for monitoring Windows Event Logs.

Checkmk's Logwatch functionality can classify newly observed messages and display them as monitoring results. Selected log messages can also be forwarded to the Event Console for further processing.

### Step 2: Configure the Windows Event Log monitoring

For the Checkmk Community Edition, review the Windows Event Log monitoring configuration supported by your installed agent version.

The Checkmk documentation describes the Windows Event Log monitoring functionality and the relevant agent configuration.

Start with the official guide:

https://docs.checkmk.com/latest/en/ec.html

For Windows Event Log filtering, configure the applicable Windows Event Log monitoring settings and select the events that are relevant to your environment.

Recommended channels:

- Security
- System
- Application

Avoid collecting every event without filtering. High-volume event collection can generate unnecessary data and make important problems harder to identify.

### Step 3: Filter security events

Start with these security events:

- 4625 — Failed logon.
- 4740 — Account locked out.
- 4720 — User account created.
- 4724 — Password reset attempt.
- 4771 — Kerberos pre-authentication failed.

Use event IDs and relevant message patterns to identify the records you want to monitor.

For example, the Windows Event Viewer can be used to verify that the expected events exist:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id      = 4625
} -MaxEvents 10
```

For account lockout events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id      = 4740
} -MaxEvents 10
```

These commands are for validating the events on the Windows server. They do not configure Checkmk by themselves.

### Step 4: Configure Logwatch

Checkmk's Logwatch functionality can classify new log messages as WARNING or CRITICAL.

For the Community Edition, the Windows Logwatch configuration is managed through the agent's configuration files and supported plug-in setup.

The Windows agent's configuration directories and plug-in requirements depend on the installed Checkmk release.

Follow the official instructions for:

- Windows Event Log monitoring.
- Logwatch configuration.
- Event filtering.
- Agent plug-in installation.

Documentation:

https://docs.checkmk.com/latest/en/monitoring_logfiles.html

**Important:** The Windows Logwatch plug-in and Windows Event Log monitoring are not interchangeable with a simple YAML list of event IDs. Use the actual Checkmk agent configuration and filtering options for your installed version.

### Step 5: Review the monitoring results

After configuring event collection:

1. Restart the Checkmk agent service if the configuration requires it.
2. Run a host connection test.
3. Run service discovery again.
4. Accept any newly discovered Logwatch services.
5. Activate pending changes.
6. Review the resulting monitoring services.

**Expected result:**

Checkmk should display the configured log-monitoring services and report new messages according to the classification rules.

---

## 10. Configure CPU and Memory Thresholds

### Exercise 4: Set Up Alerts for AD Performance Issues

Checkmk provides monitoring rules that allow administrators to define warning and critical thresholds.

For this lab, use the following example CPU thresholds:

| Status | CPU Utilization |
|---|---:|
| OK | Below 80% |
| WARNING | 80% or higher |
| CRITICAL | 90% or higher |

These are example values. Actual thresholds should be based on the normal workload and capacity of your Domain Controllers.

### Step 1: Open service monitoring rules

Navigate to the CPU utilization rule set in Checkmk.

Use the rule search to locate the relevant CPU utilization service rule.

### Step 2: Configure thresholds

Create a rule that applies to your AD DS hosts.

Set the warning and critical levels according to the lab thresholds.

### Step 3: Configure memory and disk monitoring

Repeat the process for the relevant memory and filesystem monitoring rules.

Example thresholds:

| Resource | Warning | Critical |
|---|---:|---:|
| CPU utilization | 80% | 90% |
| Memory utilization | 80% | 90% |
| Disk utilization | 80% | 90% |

### Step 4: Save and activate

Save the rules and activate pending changes.

**Expected result:**

Checkmk should evaluate CPU, memory, and disk utilization against the configured thresholds and report WARNING or CRITICAL states when the thresholds are reached.

---

## 11. Configure Notifications

### Exercise 5: Send Alerts to Administrators

Checkmk supports notifications when monitored hosts or services enter a problem state.

### Step 1: Configure notification recipients

Navigate to:

```text
Setup > Users
```

Create or review the administrator account and its notification settings.

### Step 2: Configure notification rules

Navigate to:

```text
Setup > Events > Notifications
```

Create a notification rule for the relevant hosts and services.

For this lab, configure notifications for:

- Domain Controller unavailable.
- NTDS service stopped.
- Netlogon service stopped.
- CPU usage critical.
- Disk usage critical.
- Security event monitoring service critical.

### Step 3: Configure email delivery

Configure the appropriate email notification method and mail relay settings for your environment.

Ensure that the monitoring server can send email through the approved mail infrastructure.

### Step 4: Test notifications

Use a controlled test in your lab to verify that the notification is delivered.

Do not stop a production Domain Controller service simply to test alert delivery.

**Expected result:**

Administrators should receive notifications when the configured monitoring conditions are met.

---

## 12. Create an Active Directory Monitoring Dashboard

### Exercise 6: Build a Dashboard for AD Metrics

Checkmk includes dashboards and views that provide a centralized overview of monitoring information.

### Step 1: Open the dashboard section

Navigate to the dashboard area in Checkmk.

Depending on the version, dashboard configuration is available under:

```text
Customize > Visualization > Dashboards
```

### Step 2: Create a dashboard

Create a new dashboard named:

```text
Active Directory Health Dashboard
```

### Step 3: Add monitoring views

Add views and visualizations that show:

- Domain Controller availability.
- CPU utilization.
- Memory utilization.
- Disk usage.
- Critical Windows services.
- Failed logon monitoring status.
- Account lockout monitoring status.
- Current WARNING and CRITICAL services.

### Step 4: Arrange the dashboard

Organize the dashboard into useful sections.

Suggested layout:

| Dashboard Section | Information |
|---|---|
| Server Availability | Online/offline Domain Controllers |
| Performance | CPU, memory, and disk |
| AD Services | NTDS, Netlogon, KDC, DNS |
| Security Monitoring | Failed logon and account lockout checks |
| Alerts | Current WARNING and CRITICAL services |

### Step 5: Save the dashboard

Save the dashboard and make it available to the appropriate monitoring users.

**Expected result:**

A centralized Active Directory monitoring dashboard should be available to administrators.

Note that dashboard widgets and advanced visualization options can differ between Checkmk editions.

---

## 13. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Checkmk web interface unavailable | Site or web service stopped | Check the OMD site status |
| Windows host unreachable | Network or firewall issue | Verify connectivity and agent communication |
| Agent data unavailable | Agent service stopped | Check the Windows agent service |
| No services discovered | Agent communication or host configuration problem | Run a connection test and service discovery |
| AD services not monitored | Services not selected for monitoring | Configure the Windows service monitoring rules |
| No Security events visible | Event filtering or agent configuration issue | Review Windows Event Log configuration |
| Logwatch service missing | Plug-in or Python environment not configured | Review the Logwatch installation requirements |
| CPU alert not triggered | Incorrect threshold rule or rule condition | Review the service monitoring rule |
| Email notification not received | Notification rule or mail relay problem | Test notification delivery independently |

### Useful troubleshooting commands

Check the Checkmk site:

```bash
sudo omd status mysite
```

Start the Checkmk site:

```bash
sudo omd start mysite
```

Stop the Checkmk site:

```bash
sudo omd stop mysite
```

Check the installed Checkmk version:

```bash
omd version
```

Check the Windows agent service:

```powershell
Get-Service checkmkservice
```

Restart the Windows agent service:

```powershell
Restart-Service checkmkservice
```

Check recent failed logon events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id      = 4625
} -MaxEvents 10
```

Check account lockout events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id      = 4740
} -MaxEvents 10
```

---

## 14. Security Best Practices

Monitoring infrastructure should be protected just like the systems it monitors.

Follow these recommendations:

1. **Use secure agent communication:** Prefer registered, TLS-encrypted Checkmk Agent communication.
2. **Restrict network access:** Permit monitoring traffic only between authorized systems.
3. **Use least privilege:** Avoid unnecessary administrative permissions.
4. **Protect Security Event Logs:** Grant only the permissions needed to collect relevant information.
5. **Filter event logs:** Collect only the event categories needed for monitoring.
6. **Protect administrator accounts:** Use strong passwords and appropriate access controls.
7. **Secure the web interface:** Enable HTTPS and restrict administrative access.
8. **Keep software updated:** Apply supported Checkmk, Windows Server, and agent updates.
9. **Tune monitoring thresholds:** Avoid unnecessary alerts caused by normal system activity.
10. **Protect configuration files:** Never commit passwords, private keys, or sensitive internal configuration to GitHub.

---

## 15. Suggested GitHub Repository Structure

Use the following structure to keep the project organized and easy to reproduce.

```text
Active-Directory-Checkmk-Monitoring/
│
├── README.md
│
├── configs/
│   ├── windows-agent/
│   │   └── README.md
│   │
│   └── monitoring-rules/
│       └── README.md
│
├── docs/
│   ├── installation.md
│   ├── windows-agent-setup.md
│   ├── active-directory-services.md
│   ├── event-log-monitoring.md
│   ├── notifications.md
│   └── troubleshooting.md
│
├── screenshots/
│   ├── checkmk-dashboard.png
│   ├── ad-domain-controller.png
│   ├── windows-services.png
│   ├── cpu-memory-monitoring.png
│   └── security-event-monitoring.png
│
├── LICENSE
│
└── .gitignore
```

### GitHub publishing recommendations

- Include screenshots of the working Checkmk interface.
- Document the Checkmk server and agent versions used.
- Use example IP addresses instead of real internal addresses.
- Do not upload passwords or sensitive agent registration details.
- Include the actual configuration files only after removing secrets and environment-specific information.
- Explain any edition-specific features in the documentation.

---

## 16. Learning Outcomes

After completing this project, you should understand:

- How Checkmk works as a centralized infrastructure monitoring platform.
- How to install Checkmk Raw Edition.
- How to install and register the Windows monitoring agent.
- How to add Windows Domain Controllers to monitoring.
- How automatic service discovery works.
- How to monitor CPU, memory, and disk utilization.
- How to monitor critical Active Directory services.
- How Windows Event Logs can be incorporated into monitoring.
- How to configure warning and critical thresholds.
- How to create monitoring dashboards and notifications.
- How to troubleshoot agent connectivity and monitoring issues.

---

## 17. Official Documentation and Learning Resources

| Resource | Documentation |
|---|---|
| Checkmk Website | https://checkmk.com/ |
| Checkmk Downloads | https://checkmk.com/download |
| Checkmk Installation | https://docs.checkmk.com/latest/en/install_packages_debian.html |
| Checkmk Site Setup | https://docs.checkmk.com/latest/en/intro_setup.html |
| Windows Agent Monitoring | https://docs.checkmk.com/latest/en/agent_windows.html |
| Host Administration | https://docs.checkmk.com/latest/en/hosts_setup.html |
| Service Discovery | https://docs.checkmk.com/latest/en/wato_services.html |
| Windows Event Log / Event Console | https://docs.checkmk.com/latest/en/ec.html |
| Log File Monitoring | https://docs.checkmk.com/latest/en/monitoring_logfiles.html |
| Dashboards | https://docs.checkmk.com/latest/en/dashboards.html |
| Notifications | https://docs.checkmk.com/latest/en/notification_rules.html |

---

## 18. Conclusion

This project demonstrates how Checkmk Raw Edition and the Checkmk Windows Agent can be used to monitor the operational health of Windows Active Directory servers.

By combining infrastructure monitoring, Windows service checks, event-log monitoring, dashboards, and notifications, administrators gain a centralized view of their Domain Controller environment.

The project also provides practical experience with enterprise monitoring concepts, agent-based monitoring, service discovery, alert configuration, and infrastructure troubleshooting.

**The ultimate goal is to identify infrastructure problems early, improve service availability, and maintain the reliability of enterprise Active Directory environments.**

---

**Project 05 | Active Directory Monitoring Series**

*Built for IT administrators, Windows Server engineers, infrastructure engineers, and learners developing practical enterprise monitoring skills.*
