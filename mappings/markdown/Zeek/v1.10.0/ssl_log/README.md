# Event Dossier: Zeek ssl.log
### Summary:
- **Description**: Translates a Zeek ssl.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/network_activity
  - https://docs.zeek.org/en/master/logs/ssl.html
  - https://docs.zeek.org/en/master/scripts/base/protocols/ssl/main.zeek.html#type-SSL::Info

### OCSF Version: v1.10.0

Leave out an OCSF field when its raw field is missing.

### Static value mapping:
| OCSF field                     | Value                                                  | Type    |
| ------------------------------ | ------------------------------------------------------ | ------- |
| `metadata.version`             | "1.10.0"                                               |         |
| `metadata.product.name`        | "Zeek"                                                 |         |
| `metadata.product.vendor_name` | "Zeek"                                                 |         |
| `category_uid`                 | 4                                                      | Integer |
| `class_uid`                    | 4001                                                   | Integer |
| `severity_id`                  | 1                                                      | Integer |
| `observation_point_id`         | 3 (Neither: Zeek watches the traffic as a third party) | Integer |
| `activity_id`                  | 6 (Traffic)                                            | Integer |
| `type_uid`                     | 400106                                                 | Long    |
| `initiator_id`                 | 1 (Source Endpoint)                                    | Integer |
| `connection_info.direction_id` | 0                                                      | Integer |

### Direct field mapping:
| OCSF                             | Raw                 | Zeek Field Description                                | Notes                                                                                                                           |
| -------------------------------- | ------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `time`                           | `ts`                | Time when the SSL connection was first detected.      | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.original_time`         | `ts`                | Time when the SSL connection was first detected.      | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                               |
| `metadata.logged_time`           | `_write_ts`         | Time when the log entry was written to disk.          | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.loggers[].logged_time` | `_write_ts`         | Time when the log entry was written to disk.          | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`. |
| `metadata.loggers[].name`        | `_system_name`      | Name of the sensor that wrote the log entry.          |                                                                                                                                 |
| `network_observation_point.name` | `_system_name`      | Name of the sensor that wrote the log entry.          |                                                                                                                                 |
| `metadata.log_name`              | `_path`             | Log name.                                             |                                                                                                                                 |
| `connection_info.uid`            | `uid`               | Unique ID of the connection.                          | The same `uid` as in conn.log and other Zeek logs.                                                                              |
| `src_endpoint.ip`                | `id.orig_h`         | The originator's IP address.                          | Type is ip_t.                                                                                                                   |
| `src_endpoint.port`              | `id.orig_p`         | The originator's port number.                         | Type is port_t (Integer).                                                                                                       |
| `dst_endpoint.ip`                | `id.resp_h`         | The responder's IP address.                           | Type is ip_t.                                                                                                                   |
| `dst_endpoint.port`              | `id.resp_p`         | The responder's port number.                          | Type is port_t (Integer).                                                                                                       |
| `status_detail`                  | `validation_status` | Result of certificate validation for this connection. |                                                                                                                                 |
| `tls.version`                    | `version`           | SSL/TLS version that the server chose.                | Required in `tls`: without it, leave out the object and keep its raw fields in `unmapped`.                                      |
| `tls.cipher`                     | `cipher`            | SSL/TLS cipher suite that the server chose.           |                                                                                                                                 |
| `tls.sni`                        | `server_name`       | Value of the Server Name Indicator SSL/TLS extension. |                                                                                                                                 |
| `tls.ja3_hash.value`             | `ja3`               | The JA3 fingerprint of the client.                    |                                                                                                                                 |
| `tls.ja3s_hash.value`            | `ja3s`              | The JA3S fingerprint of the server.                   |                                                                                                                                 |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                              | Raw                      | Evaluation Conditions                                                                                                               |
| --------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| `status_id`                       | `established`            | If true then "1" (Success), <br>if false then "2" (Failure). <br>Type is Integer.                                                   |
| `connection_info.protocol_ver_id` | `id.orig_h`              | "4" for an IPv4 address, "6" for an IPv6 address. <br>Type is Integer.                                                              |
| `connection_info.protocol_name`   | `version`                | If `version` starts with "DTLS" then "udp". Otherwise leave it out: ssl.log does not name the transport, and QUIC also carries TLS. |
| `connection_info.protocol_num`    | `version`                | If `version` starts with "DTLS" then "17". <br>Type is Integer.                                                                     |
| `tls.alert`                       | `last_alert`             | The number of the alert in the TLS specification, such as "46" for "certificate_unknown". <br>Type is Integer.                      |
| `tls.ja3_hash.algorithm_id`       | `ja3`                    | If `ja3` is present then "1" (MD5). <br>Type is Integer.                                                                            |
| `tls.ja3s_hash.algorithm_id`      | `ja3s`                   | If `ja3s` is present then "1" (MD5). <br>Type is Integer.                                                                           |
| `tls.tls_extension_list[]`        | `next_protocol`          | `type_id` = "16" (application_layer_protocol_negotiation), `data` = `next_protocol`.                                                |
| `observables[]`                   | `id.orig_h`, `id.resp_h` | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                               |

### Unmapped:
| OCSF       | Raw                     | Zeek Field Description                                                                                   |
| ---------- | ----------------------- | -------------------------------------------------------------------------------------------------------- |
| `unmapped` | `subject`               | Subject of the X.509 certificate offered by the server.                                                  |
| `unmapped` | `issuer`                | Issuer of the signer of the X.509 certificate offered by the server.                                     |
| `unmapped` | `client_subject`        | Subject of the X.509 certificate offered by the client.                                                  |
| `unmapped` | `client_issuer`         | Subject of the signer of the X.509 certificate offered by the client.                                    |
| `unmapped` | `cert_chain_fps`        | An ordered vector of all certificate fingerprints for the certificates offered by the server.            |
| `unmapped` | `client_cert_chain_fps` | An ordered vector of all certificate fingerprints for the certificates offered by the client.            |
| `unmapped` | `sni_matches_cert`      | Set to true if the hostname sent in the SNI matches the certificate.                                     |
| `unmapped` | `curve`                 | Elliptic curve the server chose when using ECDH/ECDHE.                                                   |
| `unmapped` | `resumed`               | Flag to indicate if the session was resumed reusing the key material exchanged in an earlier connection. |
| `unmapped` | `ssl_history`           | SSL history showing which types of packets we received in which order.                                   |

The certificate fields stay in `unmapped` because `tls.certificate` requires a serial number, and ssl.log has none. The full certificate is in x509.log, where `fingerprint` matches an entry in `cert_chain_fps`.
