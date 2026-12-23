# Event Dossier: Zeek x509.log
### Summary:
- **Description**: Translates a Zeek x509.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/network_activity
  - https://docs.zeek.org/en/master/logs/x509.html
  - https://docs.zeek.org/en/master/scripts/base/files/x509/main.zeek.html#type-X509::Info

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
| `activity_id`                  | 99 (Other)                                             | Integer |
| `activity_name`                | "Certificate details"                                  |         |
| `type_uid`                     | 400199                                                 | Long    |
| `tls.version`                  | "Unknown"                                              |         |

### Direct field mapping:
| OCSF                                   | Raw                            | Zeek Field Description                          | Notes                                                                                                                           |
| -------------------------------------- | ------------------------------ | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `time`                                 | `ts`                           | Current timestamp.                              | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.original_time`               | `ts`                           | Current timestamp.                              | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                               |
| `metadata.logged_time`                 | `_write_ts`                    | Time when the log entry was written to disk.    | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.loggers[].logged_time`       | `_write_ts`                    | Time when the log entry was written to disk.    | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`. |
| `metadata.loggers[].name`              | `_system_name`                 | Name of the sensor that wrote the log entry.    |                                                                                                                                 |
| `network_observation_point.name`       | `_system_name`                 | Name of the sensor that wrote the log entry.    |                                                                                                                                 |
| `metadata.log_name`                    | `_path`                        | Log name.                                       |                                                                                                                                 |
| `tls.certificate.version`              | `certificate.version`          | Version number.                                 | Type is string_t.                                                                                                               |
| `tls.certificate.serial_number`        | `certificate.serial`           | Serial number.                                  |                                                                                                                                 |
| `tls.certificate.subject`              | `certificate.subject`          | Subject.                                        |                                                                                                                                 |
| `tls.certificate.issuer`               | `certificate.issuer`           | Issuer.                                         |                                                                                                                                 |
| `tls.certificate.created_time`         | `certificate.not_valid_before` | Timestamp before when certificate is not valid. | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `tls.certificate.expiration_time`      | `certificate.not_valid_after`  | Timestamp after when certificate is not valid.  | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `tls.certificate.fingerprints[].value` | `fingerprint`                  | Fingerprint of the certificate.                 | The same value as in `cert_chain_fps` and `client_cert_chain_fps` in ssl.log.                                                   |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                                          | Raw                                         | Evaluation Conditions                                                                                                         |
| --------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `src_endpoint.ip`                             | `rx`, `tx`, `client_cert`                   | If `client_cert` is true then `tx`, <br>else `rx`. <br>Type is ip_t.                                                          |
| `dst_endpoint.ip`                             | `tx`, `rx`, `client_cert`                   | If `client_cert` is true then `rx`, <br>else `tx`. <br>Type is ip_t.                                                          |
| `tls.certificate.fingerprints[].algorithm_id` | `fingerprint`                               | If the value has 64 characters then "3" (SHA-256), <br>if 40 then "2" (SHA-1), <br>if 32 then "1" (MD5). <br>Type is Integer. |
| `tls.certificate.sans[]`                      | `san.dns`, `san.uri`, `san.email`, `san.ip` | One entry for each name: `name` = the value, `type` = "DNS", "URI", "email" or "IP".                                          |
| `observables[]`                               | `tx`, `rx`                                  | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                         |

### Unmapped:
| OCSF       | Raw                          | Zeek Field Description                                                                |
| ---------- | ---------------------------- | ------------------------------------------------------------------------------------- |
| `unmapped` | `certificate.key_alg`        | Name of the key algorithm.                                                            |
| `unmapped` | `certificate.sig_alg`        | Name of the signature algorithm.                                                      |
| `unmapped` | `certificate.key_type`       | Key type, if key parseable by openssl (either rsa, dsa or ec).                        |
| `unmapped` | `certificate.key_length`     | Key length in bits.                                                                   |
| `unmapped` | `certificate.exponent`       | Exponent, if RSA-certificate.                                                         |
| `unmapped` | `certificate.curve`          | Curve, if EC-certificate.                                                             |
| `unmapped` | `basic_constraints.ca`       | CA flag set?                                                                          |
| `unmapped` | `basic_constraints.path_len` | Maximum path length.                                                                  |
| `unmapped` | `host_cert`                  | Indicates if this certificate was a end-host certificate, or sent as part of a chain. |
| `unmapped` | `client_cert`                | Indicates if this certificate was sent from the client.                               |

`tls.version` is required, but x509.log does not hold it. The value "Unknown" is a placeholder. ssl.log has the real version, and the certificate fingerprint joins the two logs.

`network_activity` also requires at least one endpoint. The addresses `tx` (the side that sent the certificate) and `rx` come from the Corelight version of this log. The log that Zeek writes by default has no addresses, so add them from ssl.log before you map it.
