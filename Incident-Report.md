# SOC Incident Report | SOC-INC-001

## Executive summary

An authorized lab simulation generated failed Linux authentication events and a medium-severity Wazuh alert. Investigation identified a failed attempt to switch from `wazuh-user` to `root`. The activity was expected test behavior, not a confirmed intrusion.

## Incident details

| Field | Value |
|---|---|
| Date | 23 December 2026 |
| Classification | Failed privileged authentication |
| Severity | Medium (3) |
| Source user | `wazuh-user` |
| Target user | `root` |
| Host / agent | `wazuh` / `001` |
| Process | `su` |
| Terminal | `tty1` |
| Outcome | Failure |
| Disposition | True positive for the intended detection; authorized simulation |

## Evidence and timeline (PKT)

| Time | Observation |
|---|---|
| 20:36 | Initial alert start displayed in Alerting |
| 20:37 | Failed `su` event investigated |
| 20:54 | Discover search displayed nine failure event records in the preceding hour |
| 21:02 | Subsequent test alert started |
| 21:03 | Subsequent alert acknowledged |

The initial alert and event count are supported by the [alert screenshot](screenshots/SOC_Authentication_Alert_Generated.png) and [Discover screenshot](screenshots/Authentication_Failure_Detection.png). The later acknowledgement and expanded event details were observed in the lab session screenshots but are not separately included in this archive.

Observed log message:

```text
FAILED SU (to root) wazuh-user on tty1
```

## Analysis and impact

The source account attempted privileged authentication and the inspected event failed. The monitor matched authentication failure records and generated an alert. Nine records do not establish nine unique attempts, because multiple log sources can report the same activity. No malicious activity or successful compromise was established by this investigation; broader impact was not assessed.

## Response and recommendations

- No containment was necessary for the known authorized test.
- In production, validate the account owner, correlate successful authentications and review surrounding endpoint activity before deciding on escalation or containment.
- Restrict unnecessary privileged access and enforce appropriate authentication controls.
- Tune thresholds, group by user and host, and account for duplicate audit and journal events.

## Status

Alert acknowledged in the subsequent test. Formal alert completion was not verified. The exported monitor uses a five-minute query window, while the initial alert UI displays one hour; the historical configuration remains unverified.

**Analyst:** Abdullah Hussain
