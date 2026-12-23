# Event Dossier: Zeek rdp.log
### Summary:
- **Description**: Translates a Zeek rdp.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/rdp_activity
  - https://docs.zeek.org/en/master/logs/rdp.html
  - https://docs.zeek.org/en/master/scripts/base/protocols/rdp/main.zeek.html#type-RDP::Info

### OCSF Version: v1.10.0

Leave out an OCSF field when its raw field is missing. The sample files hold two events.

### Static value mapping:
| OCSF field                      | Value                                                  | Type    |
| ------------------------------- | ------------------------------------------------------ | ------- |
| `metadata.version`              | "1.10.0"                                               |         |
| `metadata.product.name`         | "Zeek"                                                 |         |
| `metadata.product.vendor_name`  | "Zeek"                                                 |         |
| `category_uid`                  | 4                                                      | Integer |
| `class_uid`                     | 4005                                                   | Integer |
| `severity_id`                   | 1                                                      | Integer |
| `observation_point_id`          | 3 (Neither: Zeek watches the traffic as a third party) | Integer |
| `activity_id`                   | 6 (Traffic)                                            | Integer |
| `type_uid`                      | 400506                                                 | Long    |
| `connection_info.direction_id`  | 0                                                      | Integer |
| `connection_info.protocol_name` | "tcp"                                                  |         |
| `connection_info.protocol_num`  | 6                                                      | Integer |

### Direct field mapping:
| OCSF                                | Raw               | Zeek Field Description                                                                                                         | Notes                                                                                                                           |
| ----------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `time`                              | `ts`              | Timestamp for when the event happened.                                                                                         | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.original_time`            | `ts`              | Timestamp for when the event happened.                                                                                         | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                               |
| `metadata.logged_time`              | `_write_ts`       | Time when the log entry was written to disk.                                                                                   | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.loggers[].logged_time`    | `_write_ts`       | Time when the log entry was written to disk.                                                                                   | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`. |
| `metadata.loggers[].name`           | `_system_name`    | Name of the sensor that wrote the log entry.                                                                                   |                                                                                                                                 |
| `network_observation_point.name`    | `_system_name`    | Name of the sensor that wrote the log entry.                                                                                   |                                                                                                                                 |
| `metadata.log_name`                 | `_path`           | Log name.                                                                                                                      |                                                                                                                                 |
| `connection_info.uid`               | `uid`             | Unique ID of the connection.                                                                                                   | The same `uid` as in conn.log and other Zeek logs.                                                                              |
| `src_endpoint.ip`                   | `id.orig_h`       | The originator's IP address.                                                                                                   | Type is ip_t.                                                                                                                   |
| `src_endpoint.port`                 | `id.orig_p`       | The originator's port number.                                                                                                  | Type is port_t (Integer).                                                                                                       |
| `dst_endpoint.ip`                   | `id.resp_h`       | The responder's IP address.                                                                                                    | Type is ip_t.                                                                                                                   |
| `dst_endpoint.port`                 | `id.resp_p`       | The responder's port number.                                                                                                   | Type is port_t (Integer).                                                                                                       |
| `identifier_cookie`                 | `cookie`          | Cookie value used by the client machine. This is typically a username.                                                         | Do not copy it to a user name: the client sends it before it logs in, and can send anything.                                    |
| `protocol_ver`                      | `client_build`    | RDP client version used by the client machine.                                                                                 |                                                                                                                                 |
| `status_detail`                     | `result`          | Status result for the connection. It's a mix between RDP negotiation failure messages and GCC server create response messages. |                                                                                                                                 |
| `src_endpoint.hostname`             | `client_name`     | Name of the client machine.                                                                                                    |                                                                                                                                 |
| `src_endpoint.fingerprints[].value` | `rdfp_hash`       | The RDFP fingerprint of the client.                                                                                            |                                                                                                                                 |
| `keyboard_info.keyboard_layout`     | `keyboard_layout` | Keyboard layout (language) of the client machine.                                                                              |                                                                                                                                 |
| `remote_display.physical_width`     | `desktop_width`   | Desktop width of the client machine.                                                                                           | Type is Integer.                                                                                                                |
| `remote_display.physical_height`    | `desktop_height`  | Desktop height of the client machine.                                                                                          | Type is Integer.                                                                                                                |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                                       | Raw                      | Evaluation Conditions                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------ | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status_id`                                | `auth_success`, `result` | If `auth_success` is true then "1" (Success), if false then "2" (Failure). <br>If `auth_success` is missing: <br>if `result` is "Success" then "1" (Success), <br>if `result` is a refusal ("User rejected", "Resources not available", "Rejected for symmetry breaking", "Locked conference", "INCONSISTENT_FLAGS", "HYBRID_REQUIRED_BY_SERVER" or a value that starts with "SSL_") then "2" (Failure), <br>else "0" (Unknown), as for "encrypted". <br>Type is Integer. |
| `connection_info.protocol_ver_id`          | `id.orig_h`              | "4" for an IPv4 address, "6" for an IPv6 address. <br>Type is Integer.                                                                                                                                                                                                                                                                                                                                                                                                    |
| `src_endpoint.fingerprints[].algorithm_id` | `rdfp_hash`              | If `rdfp_hash` is present then "1" (MD5). <br>Type is Integer.                                                                                                                                                                                                                                                                                                                                                                                                            |
| `remote_display.color_depth`               | `requested_color_depth`  | The number in the text, such as "24" for "24bit". <br>Type is Integer.                                                                                                                                                                                                                                                                                                                                                                                                    |
| `observables[]`                            | `id.orig_h`, `id.resp_h` | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                                                                                                                                                                                                                                                                                                                                                                     |
| `observables[]`                            | `client_name`            | `name` = "src_endpoint.hostname", `type_id` = "1" (Hostname), `value` = `client_name`.                                                                                                                                                                                                                                                                                                                                                                                    |

### Unmapped:
| OCSF       | Raw                     | Zeek Field Description                                                                                |
| ---------- | ----------------------- | ----------------------------------------------------------------------------------------------------- |
| `unmapped` | `security_protocol`     | Security protocol chosen by the server.                                                               |
| `unmapped` | `encryption_level`      | Encryption level of the connection.                                                                   |
| `unmapped` | `encryption_method`     | Encryption method of the connection.                                                                  |
| `unmapped` | `client_channels`       | The channels requested by the client.                                                                 |
| `unmapped` | `channels_joined`       | The number of channels that the client joined.                                                        |
| `unmapped` | `client_dig_product_id` | Product ID of the client machine.                                                                     |
| `unmapped` | `cert_type`             | If the connection is being encrypted with native RDP encryption, this is the type of cert being used. |
| `unmapped` | `cert_count`            | The number of certs seen. X.509 can transfer an entire certificate chain.                             |
| `unmapped` | `cert_permanent`        | Indicates if the provided certificate or certificate chain is permanent or temporary.                 |
| `unmapped` | `rdfp_string`           | The text that `rdfp_hash` is computed from.                                                           |
| `unmapped` | `inferences`            | Codes for what the sensor inferred about the session, such as the kind of authentication.             |
