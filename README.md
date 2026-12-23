# Wazuh SIEM | Authentication Failure Detection

A hands-on SOC Level 1 portfolio project demonstrating Linux authentication monitoring, custom detection engineering, alert triage and acknowledgement in an authorized virtual lab.

## Lab environment

| Component | Configuration |
|---|---|
| SIEM | Wazuh v5.0.0 |
| Virtualization | Oracle VirtualBox |
| Endpoint | Amazon Linux 2023, host `wazuh`, agent `001` |
| Detection | DQL, OpenSearch Query DSL, Painless |
| Test date | 23 December 2026 (PKT) |

## Workflow

```mermaid
flowchart LR
 A[Linux authentication events] --> B[Wazuh event index]
 B --> C[Scheduled detection query]
 C --> D[Threshold trigger]
 D --> E[Alert triage and acknowledgement]
```

## Detection logic

Discover filter:

```text
event.category: authentication AND event.outcome: failure
```

The [exported monitor](detection/authentication-failure-monitor.json) searches `wazuh-events-v5*` every minute for authentication failure events within a rolling five-minute window. Its trigger is:

```painless
ctx.results[0].hits.total.value >= 3
```

Severity is 3 (Medium). The threshold is a lab tuning choice, not a universal production standard.

## Reproduction

1. In an authorized Wazuh lab, open Discover and verify that authentication events are indexed.
2. Create a per-query monitor using the extraction query editor. Use the index, query, schedule and trigger from the exported JSON. The export is a reference; direct import compatibility has not been tested.
3. On the lab Linux console, run `su - root` and enter an incorrect password. Repeat as needed to produce matching events within the detection window, without changing account policies.
4. Verify matching events in Discover, then check Alerting after the next scheduled execution.
5. Inspect the event message, source user, target account, process and host. Acknowledge the alert after triage.

## Results and evidence

### 1. Monitor configuration
![Enabled monitor and trigger](screenshots/Custom_SOC_Monitor_Configuration.png)

### 2. Authentication failure investigation
Nine matching event records appeared in a one-hour Discover search. These are not necessarily nine distinct attempts.

![Nine matching authentication failure events](screenshots/Authentication_Failure_Detection.png)

### 3. Automated alert generation
The initial alert was displayed as active at 20:36 PKT. A later test alert was acknowledged at 21:03 PKT, approximately one minute after its recorded start, according to the lab session screenshots (not included in the original ZIP).

![Generated medium-severity alert](screenshots/SOC_Authentication_Alert_Generated.png)

See the [incident report](Incident-Report.md) for the investigation and disposition.

## Limitations and next steps

- The exported query uses five minutes; the initial alert details UI displays one hour. The exact query in force for that historical alert cannot be independently established from the archive.
- The monitor counts event records across matching hosts and users; duplicate telemetry can inflate counts. Group by host and user and validate deduplication before production deployment.
- No external notifications or automated containment are configured.
- Alert acknowledgement is not incident closure. Formal completion was not verified.
- Failed authentication alone does not establish brute force or compromise.

## Skills demonstrated

SIEM monitoring, Linux log analysis, detection engineering, query construction, alert triage, incident documentation and detection validation.

**Author:** Abdullah Hussain | BS Cybersecurity Student
