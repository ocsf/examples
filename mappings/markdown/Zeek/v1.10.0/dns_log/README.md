# Event Dossier: Zeek dns.log
### Summary:
- **Description**: Translates a Zeek dns.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/dns_activity
  - https://docs.zeek.org/en/master/logs/dns.html
  - https://docs.zeek.org/en/master/scripts/base/protocols/dns/main.zeek.html#type-DNS::Info

### OCSF Version: v1.10.0

Leave out an OCSF field when its raw field is missing.

### Static value mapping:
| OCSF field                     | Value                                                  | Type    |
| ------------------------------ | ------------------------------------------------------ | ------- |
| `metadata.version`             | "1.10.0"                                               |         |
| `metadata.product.name`        | "Zeek"                                                 |         |
| `metadata.product.vendor_name` | "Zeek"                                                 |         |
| `category_uid`                 | 4                                                      | Integer |
| `class_uid`                    | 4003                                                   | Integer |
| `severity_id`                  | 1                                                      | Integer |
| `observation_point_id`         | 3 (Neither: Zeek watches the traffic as a third party) | Integer |
| `connection_info.direction_id` | 0                                                      | Integer |

### Direct field mapping:
| OCSF                             | Raw            | Zeek Field Description                                                        | Notes                                                                                                                           |
| -------------------------------- | -------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `time`                           | `ts`           | The earliest time at which a DNS message over the connection is observed.     | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.original_time`         | `ts`           | The earliest time at which a DNS message over the connection is observed.     | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                               |
| `metadata.logged_time`           | `_write_ts`    | Time when the log entry was written to disk.                                  | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.loggers[].logged_time` | `_write_ts`    | Time when the log entry was written to disk.                                  | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`. |
| `metadata.loggers[].name`        | `_system_name` | Name of the sensor that wrote the log entry.                                  |                                                                                                                                 |
| `network_observation_point.name` | `_system_name` | Name of the sensor that wrote the log entry.                                  |                                                                                                                                 |
| `metadata.log_name`              | `_path`        | Log name.                                                                     |                                                                                                                                 |
| `connection_info.uid`            | `uid`          | Unique ID of the connection.                                                  | The same `uid` as in conn.log and other Zeek logs.                                                                              |
| `src_endpoint.ip`                | `id.orig_h`    | The originator's IP address.                                                  | Type is ip_t.                                                                                                                   |
| `src_endpoint.port`              | `id.orig_p`    | The originator's port number.                                                 | Type is port_t (Integer).                                                                                                       |
| `dst_endpoint.ip`                | `id.resp_h`    | The responder's IP address.                                                   | Type is ip_t.                                                                                                                   |
| `dst_endpoint.port`              | `id.resp_p`    | The responder's port number.                                                  | Type is port_t (Integer).                                                                                                       |
| `connection_info.protocol_name`  | `proto`        | The transport layer protocol of the connection.                               |                                                                                                                                 |
| `transaction_id`                 | `trans_id`     | A 16-bit identifier assigned by the program that generated the DNS query.     | Type is Integer. <br>Not `query.packet_uid` or `answers[].packet_uid`, which are deprecated.                                    |
| `query.hostname`                 | `query`        | The domain name that is the subject of the DNS query.                         | Required in `query`: without it, leave out the object and keep `qtype_name` and `qclass_name` in `unmapped`.                    |
| `query.type`                     | `qtype_name`   | A descriptive name for the type of the query.                                 |                                                                                                                                 |
| `answers[].rdata`                | `answers`      | The set of resource descriptions in the query answer.                         | One entry for each answer.                                                                                                      |
| `answers[].ttl`                  | `TTLs`         | The caching intervals of the associated RRs described by the `answers` field. | The entry at the same position. <br>Type is Integer.                                                                            |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                              | Raw                        | Evaluation Conditions                                                                                                                                                                                                         |
| --------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `activity_id`                     | `rcode`, `qtype`           | If `rcode` is missing then "1" (Query), because Zeek saw no response, <br>if `qtype` is missing then "2" (Response), because Zeek saw no query, <br>else "6" (Traffic). <br>Type is Integer.                                  |
| `type_uid`                        | `class_uid`, `activity_id` | (`class_uid` * 100) + `activity_id` <br>Type is long_t.                                                                                                                                                                       |
| `connection_info.protocol_num`    | `proto`                    | "tcp" is "6", "udp" is "17". <br>Type is Integer.                                                                                                                                                                             |
| `connection_info.protocol_ver_id` | `id.orig_h`                | "4" for an IPv4 address, "6" for an IPv6 address. <br>Type is Integer.                                                                                                                                                        |
| `query_time`                      | `ts`                       | If `activity_id` is not 2 (Response). Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                                                                          |
| `response_time`                   | `ts`, `rtt`                | If `rtt` is present: `ts` + `rtt`. If `activity_id` is 2 (Response): `ts`. <br>Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                                 |
| `query.class`                     | `qclass_name`              | "C_INTERNET" is "IN", "C_CHAOS" is "CH", "C_HESIOD" is "HS", "C_NONE" is "NONE", "C_ANY" is "ANY", <br>else unchanged.                                                                                                        |
| `flag_ids[]`                      | `AA`, `RD`, `RA`           | Add "1" (Authoritative Answer) if `AA`, "3" (Recursion Desired) if `RD`, "4" (Recursion Available) if `RA` is true. <br>Not "2" (Truncated Response) from `TC`, which Zeek takes from the query (see Unmapped). <br>Not `answers[].flag_ids`, which is deprecated. <br>Type is Integer. |
| `opcode_id`                       | `opcode`                   | "0" to "6" unchanged, <br>else "99" with `opcode` = `opcode_name`. <br>Type is Integer.                                                                                                                                       |
| `rcode_id`                        | `rcode`                    | Unchanged for "0" to "11" and "16" to "23", <br>"25" (Reserved) for 3841 to 4095 and 65535, <br>else "24" (Unassigned). For "24" and "25", also keep `rcode` and `rcode_name` in `unmapped`. <br>Type is Integer.             |
| `rcode`                           | `rcode`                    | The OCSF caption of `rcode_id`, such as "NoError" where Zeek has "NOERROR".                                                                                                                                                   |
| `status_id`                       | `rcode`                    | If `rcode` is missing then "0" (Unknown), <br>if 0 then "1" (Success), <br>else "2" (Failure). <br>Type is Integer.                                                                                                           |
| `observables[]`                   | `id.orig_h`, `id.resp_h`   | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                                                                                                                         |
| `observables[]`                   | `query`                    | `name` = "query.hostname", `type_id` = "1" (Hostname), `value` = `query`.                                                                                                                                                     |

### Unmapped:
| OCSF       | Raw                    | Zeek Field Description                                                                                                                    |
| ---------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `unmapped` | `qclass`               | The QCLASS value. Repeats `qclass_name`.                                                                                                  |
| `unmapped` | `qtype`                | The QTYPE value. Repeats `qtype_name`.                                                                                                    |
| `unmapped` | `TC`                   | The TC bit. Zeek takes it from the query, so it does not show a truncated response.                                                       |
| `unmapped` | `Z`                    | A 3-bit field that also holds the AD and CD bits. Zeek takes it from the query, where AD does not mean that the answer was authenticated. |
| `unmapped` | `rejected`             | Set when a response holds no resource records at all. This can also happen with NOERROR, so `status_id` uses `rcode`.                     |
| `unmapped` | `icann_host_subdomain` | The part of the query before the registered domain.                                                                                       |
| `unmapped` | `icann_domain`         | The registered domain of the query.                                                                                                       |
| `unmapped` | `icann_tld`            | The top-level domain of the query.                                                                                                        |
| `unmapped` | `is_trusted_domain`    | Whether the domain is on the sensor's list of trusted domains.                                                                            |
