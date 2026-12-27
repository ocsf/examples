# Event Dossier: Wazuh SSH Brute Force Alert
### Rule 5763, "sshd: brute force trying to get access to the system. Authentication failed."
- **Description**: Translates a Wazuh 4.14 alert, as written to `alerts.json`, to an OCSF Detection Finding. Rule 5763 fires when one source address reaches 8 failed SSH logins (rule 5760) within 120 seconds.
- **Event References**:
  - https://documentation.wazuh.com/4.14/user-manual/manager/alert-management.html
  - https://documentation.wazuh.com/4.14/user-manual/ruleset/rules/rules-classification.html
  - https://github.com/wazuh/wazuh/blob/v4.14.12/ruleset/rules/0095-sshd_rules.xml
  - https://github.com/wazuh/wazuh/blob/v4.14.12/src/analysisd/format/to_json.c
  - https://github.com/wazuh/wazuh/blob/v4.14.12/src/analysisd/format/json_extended.c

### OCSF Version: 1.10.0

The raw sample is synthetic. It was written by hand, then compared with an alert from a test Wazuh 4.14.12 manager and agent: the fields, types and rule details are the same. Addresses are from RFC 5737 and all names are made up.

Wazuh 5 uses a different format. This mapping covers Wazuh 4 only.

Detection Finding is used because the alert is the result of correlating several events. A single failed login (rule 5760) may fit Authentication (3002) better.

### Static value mapping

| OCSF | Value | Type |
| --- | --- | --- |
| `activity_id` | `1` | Integer |
| `activity_name` | `Create` | String |
| `category_uid` | `2` | Integer |
| `category_name` | `Findings` | String |
| `class_uid` | `2004` | Integer |
| `class_name` | `Detection Finding` | String |
| `type_uid` | `200401` | Integer |
| `type_name` | `Detection Finding: Create` | String |
| `status_id` | `1` | Integer |
| `status` | `New` | String |
| `is_alert` | `true` | Boolean |
| `metadata.version` | `1.10.0` | String |
| `metadata.product.name` | `Wazuh` | String |
| `metadata.product.vendor_name` | `Wazuh` | String |
| `finding_info.analytic.type_id` | `1` | Integer |
| `finding_info.analytic.type` | `Rule` | String |
| `device.type_id` | `0` | Integer |
| `device.type` | `Unknown` | String |
| `device.agent_list[0].vendor_name` | `Wazuh` | String |

The alert does not carry the Wazuh version, so `metadata.product.version` is not set.

### Direct field mapping

| OCSF | Raw | Notes |
| --- | --- | --- |
| `message` | `rule.description` | |
| `metadata.original_event_uid` | `id` | Unique within one manager only. |
| `metadata.original_time` | `timestamp` | Kept as written. |
| `metadata.reporter.hostname` | `manager.name` | Host name of the manager that raised the alert. |
| `finding_info.uid` | `id` | See `metadata.original_event_uid`. |
| `finding_info.title` | `rule.description` | |
| `finding_info.types[]` | `rule.groups[]` | |
| `finding_info.data_sources[]` | `location` | The log the agent read. One value, placed in an array. |
| `finding_info.analytic.uid` | `rule.id` | |
| `finding_info.analytic.name` | `rule.description` | Wazuh rules have no separate name. |
| `finding_info.attacks[0].tactic.name` | `rule.mitre.tactic[]` | One value for this rule. See the note below. |
| `finding_info.attacks[0].technique.uid` | `rule.mitre.id[]` | One value for this rule. |
| `finding_info.attacks[0].technique.name` | `rule.mitre.technique[]` | One value for this rule. |
| `device.hostname` | `predecoder.hostname` | From the syslog header. Wazuh sets it only for headers like `Dec 20 14:14:14 web01`, not for ISO 8601 ones; omit it then. If the agent reads relayed logs, this can be a different host from the agent. |
| `device.name` | `agent.name` | |
| `device.ip` | `agent.ip` | Omit it when the alert has no `agent.ip`, for example for the manager's own logs (agent `000`). |
| `device.agent_list[0].uid` | `agent.id` | |
| `device.agent_list[0].name` | `agent.name` | |
| `evidences[0].src_endpoint.ip` | `data.srcip` | |
| `evidences[0].src_endpoint.port` | `data.srcport` | String to integer. Port of the last attempt. |
| `evidences[0].user.name` | `data.dstuser` | Account tried in the last attempt. The rule matches on source address only, so earlier attempts may name other accounts. |
| `evidences[0].data.full_log` | `full_log` | The log line that triggered the rule. |
| `evidences[0].data.previous_output` | `previous_output` | The earlier matching lines. Usually newest first, but the order is not guaranteed. |

Wazuh lists tactics and techniques in separate arrays and drops repeated tactics, so positions do not always line up. For a rule with several techniques, do not pair them by position.

### Converted fields

| OCSF | Raw | Conversion |
| --- | --- | --- |
| `time` | `timestamp` | ISO 8601 with offset, to epoch milliseconds. This is the manager's time for the alert, not the time in the log line. |
| `finding_info.created_time` | `timestamp` | Same value as `time`. |
| `timezone_offset` | `timestamp` | Offset in minutes: `+1100` becomes `660`. |
| `severity_id` | `rule.level` | See Severity. |
| `severity` | `rule.level` | See Severity. |

### Severity

These are the level ranges the Wazuh 4.14 dashboard uses for Low, Medium, High and Critical ([source](https://github.com/wazuh/wazuh-dashboard-plugins/blob/v4.14.0/plugins/main/public/controllers/overview/components/last-alerts-stat/last-alerts-stat.tsx)). The exact level is also kept in `unmapped`.

| `rule.level` | `severity_id` | `severity` |
| --- | --- | --- |
| `0-6` | `2` | `Low` |
| `7-11` | `3` | `Medium` |
| `12-14` | `4` | `High` |
| `15-16` | `5` | `Critical` |

### Observables

| Name | Type |
| --- | --- |
| `evidences[0].src_endpoint.ip` | IP Address (2) |
| `evidences[0].user.name` | User Name (4) |
| `device.hostname` | Hostname (1) |

### Unmapped

These keep their original path under `unmapped`.

| Raw | Reason |
| --- | --- |
| `rule.level` | Exact level, which the severity ranges lose. |
| `rule.frequency` | The rule's threshold, not a count of events. |
| `rule.firedtimes` | A running counter for the rule, not part of this finding. |
| `rule.mail` | Whether Wazuh would send an email. |
| `rule.gdpr[]` | Compliance tag on the rule, not a compliance result. |
| `rule.hipaa[]` | As above. |
| `rule.nist_800_53[]` | As above. |
| `rule.pci_dss[]` | As above. |
| `rule.tsc[]` | As above. |
| `predecoder.program_name` | An OCSF process needs an ID, and Wazuh does not provide one as a field. |
| `predecoder.timestamp` | Copied from the log header. Traditional syslog headers have no year or time zone, so it is not converted. |
| `decoder.parent` | Wazuh parsing detail. |
| `decoder.name` | Wazuh parsing detail. |
