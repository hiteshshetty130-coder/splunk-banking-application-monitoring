# Splunk SPL Queries: Banking Application Monitoring & Incident Management

## Project Overview

This document contains the Splunk Search Processing Language (SPL) queries used for application log analysis, monitoring, troubleshooting, and simulated incident investigations.

**Tool:** Splunk Enterprise  
**Index:** `banking_logs`  
**Dataset:** 1,800 synthetic banking application log events

**Search Time Range:** All time

---

## 1. Application Log Analysis

### 1.1 Count Total Application Logs

```spl
index=banking_logs
| stats count as total_requests
```

**Result:** 1,800 events

### 1.2 Analyze Application Log Levels

```spl
index=banking_logs
| stats count by level
```

**Results:**
- INFO: 1,114
- WARN: 391
- ERROR: 295

### 1.3 Identify HTTP 500 Errors

```spl
index=banking_logs status=500
| stats count as total_http_500_errors
```

**Result:** 221 HTTP 500 errors

### 1.4 Identify Errors by API Endpoint

```spl
index=banking_logs status=500
| stats count by endpoint
| sort -count
```

**Finding:** The Payment API recorded 147 HTTP 500 errors.

---

## 2. Payment API Failure Investigation

### 2.1 Analyze Payment Failure Reasons

```spl
index=banking_logs endpoint="/payment" status=500
| stats count by error_message
| sort -count
```

**Results:**
- payment_gateway_unavailable: 80
- db_connection_timeout: 43
- internal_server_error: 24

### 2.2 Identify Affected Application Servers

```spl
index=banking_logs endpoint="/payment" error_message="payment_gateway_unavailable"
| stats count as failures by extracted_host
```

**Results:**
- app-server-01: 40
- app-server-02: 40

### 2.3 Analyze Payment Gateway Failure Trends

```spl
index=banking_logs endpoint="/payment" error_message="payment_gateway_unavailable"
| timechart span=5m count as gateway_failures
```

**Finding:** The highest recorded concentration was 25 failures within five minutes.

### 2.4 Identify Failed Transactions

```spl
index=banking_logs endpoint="/payment" error_message="payment_gateway_unavailable"
| table _time transaction_id status error_message
| sort _time
```

### 2.5 Investigate an Individual Transaction

```spl
index=banking_logs transaction_id="TXN101400"
| table _time endpoint status response_time_ms error_message extracted_host
```

**Findings:**
- Transaction ID: TXN101400
- HTTP Status: 500
- Response Time: 2,410 ms
- Error: payment_gateway_unavailable
- Application Server: app-server-02

---

## 3. Database Connection Timeout Investigation

### 3.1 Count Database Timeout Events

```spl
index=banking_logs endpoint="/payment" error_message="db_connection_timeout"
| stats count as total_timeouts
```

**Result:** 68 timeout events

### 3.2 Analyze Timeouts by Application Server

```spl
index=banking_logs endpoint="/payment" error_message="db_connection_timeout"
| stats count as timeout_count by extracted_host
| sort -timeout_count
```

**Results:**
- app-server-01: 31
- app-server-02: 37

### 3.3 Analyze HTTP Status Codes

```spl
index=banking_logs endpoint="/payment" error_message="db_connection_timeout"
| stats count as timeout_count by status
```

**Results:**
- HTTP 500: 43
- HTTP 503: 25

### 3.4 Identify Database Timeout Spikes

```spl
index=banking_logs endpoint="/payment" error_message="db_connection_timeout"
| timechart span=5m count as db_timeouts
| sort -db_timeouts
| head 5
```

**Finding:** The highest concentration was 21 timeout events during the five-minute interval beginning at 10:10 AM.

---

## 4. API Performance Investigation

### 4.1 Identify Slow Orders API Requests

```spl
index=banking_logs endpoint="/orders"
| where response_time_ms > 3000
| stats count as slow_requests
```

**Result:** 90 slow requests

### 4.2 Analyze Slow Requests by Server

```spl
index=banking_logs endpoint="/orders"
| where response_time_ms > 3000
| stats count as slow_requests
        avg(response_time_ms) as avg_response_time
        max(response_time_ms) as max_response_time
        by extracted_host
| eval avg_response_time=round(avg_response_time,2)
```

**Findings:**

| Server | Slow Requests | Average Response Time |
|---|---:|---:|
| app-server-01 | 45 | 5,541 ms |
| app-server-02 | 45 | 5,332 ms |

**Maximum recorded response time:** 7,398 ms

### 4.3 Identify Performance-Related Error Messages

```spl
index=banking_logs endpoint="/orders"
| where response_time_ms > 3000
| stats count by error_message
```

**Finding:** 90 slow requests were associated with `slow_db_query`.

### 4.4 Analyze Slow Request Trends

```spl
index=banking_logs endpoint="/orders"
| where response_time_ms > 3000
| timechart span=5m count as slow_requests
```

**Finding:** Three consecutive five-minute intervals recorded 25 slow requests each.

---

## 5. Login Failure Investigation

### 5.1 Count Failed Login Attempts

```spl
index=banking_logs endpoint="/login" status=401
| stats count as failed_logins
        dc(user_id) as affected_users
        dc(extracted_host) as affected_servers
```

**Results:**
- Failed login attempts: 107
- Unique affected users: 75
- Affected servers: 2

### 5.2 Analyze Login Failures by Server

```spl
index=banking_logs endpoint="/login" status=401
| stats count as failed_logins by extracted_host
```

**Results:**
- app-server-01: 52
- app-server-02: 55

### 5.3 Identify Login Failure Reasons

```spl
index=banking_logs endpoint="/login" status=401
| stats count as failures by error_message
```

**Finding:** All 107 failures were associated with `invalid_credentials`.

### 5.4 Analyze Login Failure Trends

```spl
index=banking_logs endpoint="/login" status=401
| timechart span=5m count as failed_logins
```

**Finding:** Three consecutive five-minute intervals recorded 25 login failures each.

---

## 6. Splunk Alert Queries

Four scheduled alerts were configured and validated using historical application logs.

### Alert 1: High HTTP 500 Errors

**Condition:** More than 20 errors within five minutes.

```spl
index=banking_logs status=500
| timechart span=5m count as http_500_errors
| where http_500_errors > 20
```

### Alert 2: Payment Gateway Failures

**Condition:** More than 10 gateway failures within five minutes.

```spl
index=banking_logs endpoint="/payment" error_message="payment_gateway_unavailable"
| timechart span=5m count as gateway_failures
| where gateway_failures > 10
```

### Alert 3: Slow Orders API

**Condition:** More than 10 requests exceeding 3 seconds within five minutes.

```spl
index=banking_logs endpoint="/orders"
| where response_time_ms > 3000
| timechart span=5m count as slow_requests
| where slow_requests > 10
```

### Alert 4: Database Connection Timeouts

**Condition:** More than 5 database timeouts within five minutes.

```spl
index=banking_logs endpoint="/payment" error_message="db_connection_timeout"
| timechart span=5m count as db_timeouts
| where db_timeouts > 5
```

**Alert Configuration:**
- Type: Scheduled
- Frequency: Every five minutes
- Cron: `*/5 * * * *`
- Trigger Condition: Number of Results > 0
- Action: Add to Triggered Alerts

**Note:** These alert queries were tested against historical data. Live alert triggering was not demonstrated.

---

## 7. SPL Commands Practiced

| Command | Purpose |
|---|---|
| `stats` | Calculate statistics |
| `count` | Count matching events |
| `dc()` | Count distinct values |
| `avg()` | Calculate average values |
| `max()` | Identify maximum values |
| `earliest()` | Find earliest event |
| `latest()` | Find latest event |
| `where` | Filter events using conditions |
| `sort` | Sort search results |
| `table` | Display selected fields |
| `timechart` | Analyze events over time |
| `eval` | Calculate or modify fields |
| `round()` | Round numerical values |
| `convert ctime()` | Convert timestamps to readable format |
| `head` | Limit displayed results |
| `addcoltotals` | Add a total row |

---

## 8. Conclusion

Using Splunk Enterprise and SPL, I performed hands-on application monitoring and troubleshooting across 1,800 synthetic banking application log events.

The investigations covered HTTP errors, payment failures, database connection timeouts, slow API responses, and authentication failures.

These queries demonstrate practical skills relevant to L1/L2 Application Support and Production Support roles.

**Project Author:** Hitesh Kumar Shetty