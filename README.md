# Banking Application Monitoring & Incident Management Using Splunk

## 📌 Project Overview

This project demonstrates application monitoring, log analysis, alert configuration, and incident investigation using Splunk Enterprise.

The project simulates an L1/L2 Application Support environment in which banking application logs are analyzed to identify application errors, failed transactions, database connectivity issues, and API performance degradation.

The project uses **1,800 synthetic banking application log events** to simulate production-like incidents.

## 🎯 Project Objectives

- Centralize banking application logs using Splunk.
- Analyze application errors using SPL.
- Monitor application health through dashboards.
- Configure scheduled alerts for application failures.
- Investigate simulated production incidents.
- Document findings and suspected root causes.

## 🛠️ Technologies Used

- Splunk Enterprise
- Splunk Search Processing Language (SPL)
- Splunk Classic Dashboard
- CSV Application Logs
- GitHub

## 📊 Project Implementation

### 1. Log Ingestion

- Imported 1,800 banking application log events.
- Created the `banking_logs` index.
- Configured CSV source type and timestamp extraction.
- Verified successful ingestion using SPL.

### 2. Application Log Analysis

Performed SPL investigations to identify:

- HTTP 500 and 503 errors
- Payment gateway failures
- Database connection timeouts
- Failed login attempts
- Slow API requests
- Affected application servers
- Incident timelines and error spikes

### 3. Application Monitoring Dashboard

Developed a six-panel Splunk dashboard containing:

1. Total Application Requests
2. HTTP 500 Errors
3. Application Error Trends
4. Payment Transaction Failures
5. Slow Orders API Requests
6. Database Connection Timeouts

Configured visualizations using Single Value panels, line charts, and bar charts.

### 4. Alert Configuration

Configured four scheduled alerts:

| Alert | Condition |
|---|---|
| High HTTP 500 Errors | More than 20 errors in 5 minutes |
| Payment Gateway Failures | More than 10 failures in 5 minutes |
| Slow Orders API | More than 10 slow requests in 5 minutes |
| Database Connection Timeouts | More than 5 timeouts in 5 minutes |

Alerts were configured to run every five minutes.

Alert conditions were validated against historical log data.

### 5. Incident Investigation

Investigated four simulated incidents:

| Incident | Investigation | Findings |
|---|---|---|
| INC001 | Payment Gateway Failure | 80 failed transactions |
| INC002 | Database Connection Timeout | 68 timeout events |
| INC003 | Slow Orders API | 90 slow requests |
| INC004 | Multiple Login Failures | 107 failed login attempts |

For each incident, performed log analysis, server-level investigation, timeline analysis, and suspected root cause identification.

## 🔍 Key Project Findings

- Analyzed 1,800 application log events.
- Identified 221 HTTP 500 errors.
- Investigated 80 payment gateway failures.
- Identified 68 database connection timeout events.
- Analyzed 90 slow Orders API requests.
- Investigated 107 HTTP 401 login failures.
- Configured six dashboard panels and four scheduled alerts.

## 💼 Application Support Skills Demonstrated

- Application log monitoring
- SPL query development
- HTTP error troubleshooting
- Transaction-level investigation
- API performance analysis
- Database error investigation
- Alert configuration
- Incident analysis
- Root cause investigation
- Escalation planning

## ⚠️ Project Scope

This project uses synthetic banking application logs for educational purposes.

The incidents are simulated, and the investigation findings are based on historical log analysis.

The project does not involve a live banking application or actual production incident resolution.

## 👨‍💻 Author

Hitesh Kumar Shetty

**Target Role:** Application Support Engineer / Production Support Engineer