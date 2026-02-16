Production Web VM using Azure Monitor & Log Analytics

Project Overview:

In this project, I set up monitoring for a production-style Azure Virtual Machine using Azure Monitor. The main goal was to collect system logs and performance data, verify that the VM is sending data correctly, and make troubleshooting easier when issues happen.

This project helped me understand how real monitoring works in Azure instead of just creating resources.

What I Built

One Linux Virtual Machine running in Azure

Log Analytics Workspace to store logs

Azure Monitor Agent (AMA) installed on the VM

Data Collection Rule (DCR) to collect system data

Verified logs using KQL queries

Architecture

Flow:

VM → Azure Monitor Agent → Data Collection Rule → Log Analytics Workspace → KQL Queries

Step-by-Step Work Done

Created a Linux Virtual Machine in Azure.

Created a Log Analytics Workspace in the same region.

Installed Azure Monitor Agent (AMA) on the VM.

Created a Data Collection Rule (DCR) for the VM.

Selected platform type as All

Enabled Performance Counters (CPU, Memory, Disk)

Enabled Linux Syslog for system logs

Attached the DCR to the VM.

Waited for data ingestion and verified logs in Log Analytics.

Used KQL queries to check performance and system logs.

Troubleshot issues when logs were not appearing and fixed configuration gaps.

Sample KQL Queries Used
Perf
| order by TimeGenerated desc

Syslog
| order by TimeGenerated desc


These queries helped confirm that the VM was actively sending data.

Challenges Faced

Heartbeat table was not visible initially

Logs were not appearing immediately after configuration

Understood that AMA + DCR is mandatory for log collection

Learned that diagnostic settings alone are not enough anymore

What I Learned

How Azure Monitor Agent works

Why Data Collection Rules are important

How logs flow from VM to Log Analytics

How to verify monitoring using KQL

How real production monitoring issues look and how to troubleshoot them

Project Outcome

This setup helps reduce troubleshooting time and improves system reliability by providing visibility into VM health and system behavior.

Future Improvements

Add alert rules for CPU and VM heartbeat

Configure action groups for email alerts

Create dashboards using Azure Workbooks

Simulate incidents for alert testing

Screenshots:
Screenshots are attached in main Document.

Conclusion:
This project gave me hands-on experience with Azure monitoring in a real-world way. Instead of just following theory, I learned how monitoring actually behaves in production and how to fix issues when data does not appear as expected.
