# Banking Application Incident Investigation & RCA

**Project:** Banking Application Monitoring & Incident Management  
**Tool:** Splunk Enterprise  
**Index:** `banking_logs`  
**Dataset:** 1,800 synthetic application logs  
**Incidents Investigated:** 4

## 1. Incident Summary

| Incident ID | Incident | Findings |
|---|---|---|
| INC001 | Payment Gateway Failure | 80 failed transactions across 2 servers |
| INC002 | Database Connection Timeout | 68 timeouts affecting 68 transactions |
| INC003 | Slow Orders API | 90 slow requests; maximum latency 7.398 seconds |
| INC004 | Multiple Login Failures | 107 failed logins affecting 75 users |

## 2. Investigation Findings

### INC001: Payment Gateway Failure
- **Affected API:** `/payment`
- **HTTP Status:** 500
- **Affected Servers:** 2 (40 failures each)
- **Peak:** 25 failures in 5 minutes
- **Suspected Cause:** Shared payment gateway dependency issue.
- **Recommended Action:** Escalate to the payment integration team for gateway availability and connectivity checks.

### INC002: Database Connection Timeout
- **Affected API:** `/payment`
- **Total Timeouts:** 68
- **HTTP 500:** 43 events
- **HTTP 503:** 25 events
- **Affected Servers:** app-server-01 (31), app-server-02 (37)
- **Peak:** 21 timeouts in 5 minutes
- **Suspected Cause:** Database connectivity or connection management issue.
- **Recommended Action:** Escalate to the DBA/application team.

### INC003: Slow Orders API
- **Affected API:** `/orders`
- **Slow Requests:** 90 (response time >3 seconds)
- **Affected Servers:** 2 (45 requests each)
- **Maximum Response Time:** 7,398 ms
- **Error Message:** `slow_db_query`
- **Suspected Cause:** Database query performance degradation.
- **Recommended Action:** Escalate for SQL query and database performance investigation.

### INC004: Multiple Login Failures
- **Affected API:** `/login`
- **HTTP Status:** 401
- **Failed Attempts:** 107
- **Unique Users:** 75
- **Affected Servers:** 2
- **Error Message:** `invalid_credentials`
- **Suspected Cause:** Invalid authentication credentials.
- **Recommended Action:** Investigate authentication patterns and escalate unusual activity to the identity/security team.

## 3. Troubleshooting Approach

For each incident, I followed these steps:

1. Identified application errors using SPL.
2. Filtered logs by API endpoint and error message.
3. Analyzed HTTP status codes.
4. Identified affected servers and transactions.
5. Investigated incident timelines using `timechart`.
6. Documented suspected causes and recommended escalation.

## 4. Skills Demonstrated

- Splunk SPL
- Application Log Analysis
- HTTP 401/500/503 Troubleshooting
- Transaction-Level Investigation
- API Performance Monitoring
- Incident Investigation
- Root Cause Analysis
- Escalation Planning

## 5. Conclusion

Successfully investigated four simulated banking application incidents using Splunk Enterprise.

Identified application failures, analyzed affected transactions and servers, investigated performance issues, and documented suspected root causes.

**Note:** All incidents were simulated using historical logs. Actual production recovery was not performed, and underlying technical root causes were not independently confirmed.

**Author:** Hitesh Kumar Shetty