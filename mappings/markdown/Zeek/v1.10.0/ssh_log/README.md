# Event Dossier: Zeek ssh.log
### Summary:
- **Description**: Translates a Zeek ssh.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/ssh_activity
  - https://docs.zeek.org/en/master/logs/ssh.html
  - https://docs.zeek.org/en/master/scripts/base/protocols/ssh/main.zeek.html#type-SSH::Info

### OCSF Version: v1.10.0

Leave out an OCSF field when its raw field is missing.

### Static value mapping:
| OCSF field                      | Value                                                  | Type    |
| ------------------------------- | ------------------------------------------------------ | ------- |
| `metadata.version`              | "1.10.0"                                               |         |
| `metadata.product.name`         | "Zeek"                                                 |         |
| `metadata.product.vendor_name`  | "Zeek"                                                 |         |
| `category_uid`                  | 4                                                      | Integer |
| `class_uid`                     | 4007                                                   | Integer |
| `severity_id`                   | 1                                                      | Integer |
| `observation_point_id`          | 3 (Neither: Zeek watches the traffic as a third party) | Integer |
| `activity_id`                   | 6 (Traffic)                                            | Integer |
| `type_uid`                      | 400706                                                 | Long    |
| `connection_info.protocol_name` | "tcp"                                                  |         |
| `connection_info.protocol_num`  | 6                                                      | Integer |

### Direct field mapping:
| OCSF                             | Raw                     | Zeek Field Description                                                        | Notes                                                                                                                           |
| -------------------------------- | ----------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `time`                           | `ts`                    | Time when the SSH connection began.                                           | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.original_time`         | `ts`                    | Time when the SSH connection began.                                           | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                               |
| `metadata.logged_time`           | `_write_ts`             | Time when the log entry was written to disk.                                  | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.loggers[].logged_time` | `_write_ts`             | Time when the log entry was written to disk.                                  | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`. |
| `metadata.loggers[].name`        | `_system_name`          | Name of the sensor that wrote the log entry.                                  |                                                                                                                                 |
| `network_observation_point.name` | `_system_name`          | Name of the sensor that wrote the log entry.                                  |                                                                                                                                 |
| `metadata.log_name`              | `_path`                 | Log name.                                                                     |                                                                                                                                 |
| `connection_info.uid`            | `uid`                   | Unique ID of the connection.                                                  | The same `uid` as in conn.log and other Zeek logs.                                                                              |
| `src_endpoint.ip`                | `id.orig_h`             | The originator's IP address.                                                  | Type is ip_t.                                                                                                                   |
| `src_endpoint.port`              | `id.orig_p`             | The originator's port number.                                                 | Type is port_t (Integer).                                                                                                       |
| `dst_endpoint.ip`                | `id.resp_h`             | The responder's IP address.                                                   | Type is ip_t.                                                                                                                   |
| `dst_endpoint.port`              | `id.resp_p`             | The responder's port number.                                                  | Type is port_t (Integer).                                                                                                       |
| `protocol_ver`                   | `version`               | SSH major version (1, 2, or unset).                                           | Type is string_t.                                                                                                               |
| `src_endpoint.agent_list[].name` | `client`                | The client's version string.                                                  |                                                                                                                                 |
| `dst_endpoint.agent_list[].name` | `server`                | The server's version string.                                                  |                                                                                                                                 |
| `client_hassh.fingerprint.value` | `hassh`                 | The HASSH fingerprint of the client.                                          |                                                                                                                                 |
| `client_hassh.algorithm`         | `hasshAlgorithms`       | The algorithms that the client offered, which `hassh` is computed from.       |                                                                                                                                 |
| `server_hassh.fingerprint.value` | `hasshServer`           | The HASSH fingerprint of the server.                                          |                                                                                                                                 |
| `server_hassh.algorithm`         | `hasshServerAlgorithms` | The algorithms that the server offered, which `hasshServer` is computed from. |                                                                                                                                 |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                                    | Raw                                                                   | Evaluation Conditions                                                                                                    |
| --------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `status_id`                             | `auth_success`                                                        | If true then "1" (Success), <br>if false then "2" (Failure), <br>else "0" (Unknown). <br>Type is Integer.                |
| `connection_info.direction_id`          | `direction`                                                           | If "INBOUND" then "1", <br>if "OUTBOUND" then "2", <br>else "0" (Unknown). <br>Type is Integer.                          |
| `connection_info.protocol_ver_id`       | `id.orig_h`                                                           | "4" for an IPv4 address, "6" for an IPv6 address. <br>Type is Integer.                                                   |
| `src_endpoint.agent_list[].type_id`     | `client`                                                              | If `client` is present then "9" (Remote Access). <br>Type is Integer.                                                    |
| `dst_endpoint.agent_list[].type_id`     | `server`                                                              | If `server` is present then "9" (Remote Access). <br>Type is Integer.                                                    |
| `client_hassh.fingerprint.algorithm_id` | `hassh`                                                               | If `hassh` is present then "20" (HASSH). <br>Type is Integer.                                                            |
| `server_hassh.fingerprint.algorithm_id` | `hasshServer`                                                         | If `hasshServer` is present then "20" (HASSH). <br>Type is Integer.                                                      |
| `src_endpoint.location.city`            | `remote_location.city`, `direction`                                   | `src_endpoint.location`, or `dst_endpoint.location` if `direction` is "OUTBOUND", because Zeek looks up the remote side. |
| `src_endpoint.location.country`         | `remote_location.country_code`, `direction`                           | As for `city`.                                                                                                           |
| `src_endpoint.location.region`          | `remote_location.country_code`, `remote_location.region`, `direction` | As for `city`. Join both as an ISO 3166-2 code, such as "US-OH".                                                         |
| `src_endpoint.location.lat`             | `remote_location.latitude`, `direction`                               | As for `city`. <br>Type is float_t.                                                                                      |
| `src_endpoint.location.long`            | `remote_location.longitude`, `direction`                              | As for `city`. <br>Type is float_t.                                                                                      |
| `observables[]`                         | `id.orig_h`, `id.resp_h`                                              | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                    |

### Unmapped:
| OCSF       | Raw                    | Zeek Field Description                                                                                         |
| ---------- | ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| `unmapped` | `auth_attempts`        | The number of authentication attempts we observed. Not `count`, which is the number of events in an aggregate. |
| `unmapped` | `inferences`           | Codes for what the sensor inferred about the session, such as the kind of authentication.                      |
| `unmapped` | `cipher_alg`           | The encryption algorithm in use.                                                                               |
| `unmapped` | `mac_alg`              | The signing (MAC) algorithm in use.                                                                            |
| `unmapped` | `compression_alg`      | The compression algorithm in use.                                                                              |
| `unmapped` | `kex_alg`              | The key exchange algorithm in use.                                                                             |
| `unmapped` | `host_key_alg`         | The server host key's algorithm.                                                                               |
| `unmapped` | `host_key`             | The server's key fingerprint, in older Zeek versions.                                                          |
| `unmapped` | `host_key_fingerprint` | The server's key fingerprint.                                                                                  |
| `unmapped` | `hasshVersion`         | The version of the HASSH package.                                                                              |
| `unmapped` | `cshka`                | The host key algorithms that the client offered.                                                               |
| `unmapped` | `sshka`                | The host key algorithms that the server offered.                                                               |
