# SIEM Integration - Detection Rules

## Splunk Queries

```spl
# Find web shell uploads
index=main sourcetype=apache OR sourcetype=nginx
| search method=POST uri=/upload*
| search status=200
| table _time, src_ip, uri, status, user_agent
```

```spl
# Detect PHP execution from uploads
index=main sourcetype=apache
| search uri=/uploads*.php
| search method=GET
| stats count by src_ip, uri
| where count > 5
```

```spl
# Unusual User-Agent with uploads
index=main method=POST status=200
| search user_agent IN (curl*, wget*, python*)
| table _time, src_ip, uri, user_agent
```

## ELK Stack Queries

```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "method": "POST" } },
        { "match": { "uri": "upload" } },
        { "match": { "status_code": 200 } }
      ]
    }
  }
}
```

## Alert Rules

**Rule: Web Shell Upload Detection**
```
Condition:
  POST to /upload* endpoint
  AND HTTP 200 response
  AND suspicious User-Agent
  
Action: Alert with severity HIGH
```

**Rule: Web Shell Execution**
```
Condition:
  GET to *.php in /uploads directory
  AND cmd= parameter present
  
Action: Alert with severity CRITICAL
```

