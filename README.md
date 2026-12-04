# Simple Monitoring Dashboard

Project URL:
https://roadmap.sh/projects/simple-monitoring-dashboard

## Server Details

- Provider: AWS EC2
- OS: Amazon Linux
- Monitoring Tool: Netdata
- Dashboard Port: 19999

## Steps Completed

1. Created an EC2 instance on AWS.
2. Connected to the server using SSH.
3. Installed Netdata using the official installation script.
4. Enabled and started the Netdata service.
5. Configured AWS Security Group to allow port 19999.
6. Verified Netdata service status.
7. Accessed the monitoring dashboard through a web browser.
8. Monitored system metrics including CPU, Memory, Disk, and Network usage.
9. Configured a custom CPU usage alert.
10. Tested monitoring by generating CPU load on the server.

## Metrics Monitored

- CPU Utilization
- Memory Usage
- Disk Usage
- Disk I/O
- Network Traffic
- System Load

## Alert Configuration

- CPU Usage Alert
- Alert threshold configured for high CPU utilization

## Dashboard Access

```text
http://<EC2-Public-IP>:19999
