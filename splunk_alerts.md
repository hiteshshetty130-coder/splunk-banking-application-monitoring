# Splunk Alert Configuration

## Project: Banking Application Monitoring & Incident Management

**Tool:** Splunk Enterprise  
**Index:** `banking_logs`  
**Total Alerts:** 4  
**Status:** Configured and Enabled

## 1. Objective

To configure scheduled Splunk alerts for detecting application failures, payment gateway errors, slow API responses, and database connection timeouts.

## 2. Alerts Configured

| Alert Name | Trigger Threshold | Severity |
|---|---|---|
| High HTTP 500 Errors | More than 20 errors in 5 minutes | High |
| Payment Gateway Failure Alert | More than 10 failures in 5 minutes | High |
| Slow Orders API Response Alert | More than 10 slow requests in 5 minutes | Medium |
| Payment API Database Timeout Alert | More than 5 timeouts in 5 minutes | High |

## 3. Alert Configuration Settings

All four alerts were configured with:

- **Alert Type:** Scheduled
- **Cron Expression:** `*/5 * * * *`
- **Execution Frequency:** Every 5 minutes
- **Search Time Range:** Last 5 minutes
- **Trigger Condition:** Number of Results > 0
- **Trigger Mode:** Once
- **Trigger Action:** Add to Triggered Alerts
- **Permissions:** Private

## 4. Historical Alert Testing Results

| Alert | Matching Intervals | Maximum Events |
|---|---:|---:|
| High HTTP 500 Errors | 3 | 25 |
| Payment Gateway Failures | 3 | 25 |
| Slow Orders API Requests | 4 | 25 |
| Database Connection Timeouts | 4 | 21 |

The alert conditions were validated using historical banking application logs.

## 5. Alert Verification

After configuring each alert:

1. Opened Splunk Search & Reporting.
2. Navigated to Alerts.
3. Verified that the saved alert was listed.
4. Confirmed its status was Enabled.

## 6. Important Limitation

The project uses historical synthetic logs.

Although all four scheduled alerts were configured and enabled, actual live alert triggering was not demonstrated.

## 7. Skills Demonstrated

- Scheduled alert configuration
- SPL-based threshold detection
- Cron scheduling
- Alert trigger conditions
- Alert severity configuration
- Alert action configuration
- Historical alert testing

## 8. Conclusion

Successfully configured four scheduled Splunk alerts to detect common banking application issues.

Validated the alert conditions against historical application logs and verified that all four alerts were saved and enabled.

These activities demonstrate foundational application monitoring and incident detection skills relevant to L1/L2 Application Support roles.

**Author:** Hitesh Kumar Shetty