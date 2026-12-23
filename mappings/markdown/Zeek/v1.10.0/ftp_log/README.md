# Event Dossier: Zeek ftp.log
### Summary:
- **Description**: Translates a Zeek ftp.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/ftp_activity
  - https://docs.zeek.org/en/master/logs/ftp.html
  - https://docs.zeek.org/en/master/scripts/base/protocols/ftp/info.zeek.html#type-FTP::Info

### OCSF Version: v1.10.0

Leave out an OCSF field when its raw field is missing.

### Static value mapping:
| OCSF field                      | Value                                                  | Type    |
| ------------------------------- | ------------------------------------------------------ | ------- |
| `metadata.version`              | "1.10.0"                                               |         |
| `metadata.product.name`         | "Zeek"                                                 |         |
| `metadata.product.vendor_name`  | "Zeek"                                                 |         |
| `category_uid`                  | 4                                                      | Integer |
| `class_uid`                     | 4008                                                   | Integer |
| `severity_id`                   | 1                                                      | Integer |
| `observation_point_id`          | 3 (Neither: Zeek watches the traffic as a third party) | Integer |
| `connection_info.direction_id`  | 0                                                      | Integer |
| `connection_info.protocol_name` | "tcp"                                                  |         |
| `connection_info.protocol_num`  | 6                                                      | Integer |

### Direct field mapping:
| OCSF                             | Raw                   | Zeek Field Description                                               | Notes                                                                                                                           |
| -------------------------------- | --------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `time`                           | `ts`                  | Time when the command was sent.                                      | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.original_time`         | `ts`                  | Time when the command was sent.                                      | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                               |
| `metadata.logged_time`           | `_write_ts`           | Time when the log entry was written to disk.                         | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.loggers[].logged_time` | `_write_ts`           | Time when the log entry was written to disk.                         | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`. |
| `metadata.loggers[].name`        | `_system_name`        | Name of the sensor that wrote the log entry.                         |                                                                                                                                 |
| `network_observation_point.name` | `_system_name`        | Name of the sensor that wrote the log entry.                         |                                                                                                                                 |
| `metadata.log_name`              | `_path`               | Log name.                                                            |                                                                                                                                 |
| `connection_info.uid`            | `uid`                 | Unique ID of the connection.                                         | The same `uid` as in conn.log and other Zeek logs.                                                                              |
| `src_endpoint.ip`                | `id.orig_h`           | The originator's IP address.                                         | Type is ip_t.                                                                                                                   |
| `src_endpoint.port`              | `id.orig_p`           | The originator's port number.                                        | Type is port_t (Integer).                                                                                                       |
| `dst_endpoint.ip`                | `id.resp_h`           | The responder's IP address.                                          | Type is ip_t.                                                                                                                   |
| `dst_endpoint.port`              | `id.resp_p`           | The responder's port number.                                         | Type is port_t (Integer).                                                                                                       |
| `command`                        | `command`             | Command given by the client.                                         | The command alone, without `arg`.                                                                                               |
| `codes[]`                        | `reply_code`          | Reply code from the server in response to the command.               | Type is Integer.                                                                                                                |
| `status_code`                    | `reply_code`          | Reply code from the server in response to the command.               | Type is string_t.                                                                                                               |
| `command_responses[]`            | `reply_msg`           | Reply message from the server in response to the command.            |                                                                                                                                 |
| `status_detail`                  | `reply_msg`           | Reply message from the server in response to the command.            |                                                                                                                                 |
| `port`                           | `data_channel.resp_p` | The port at which the acceptor is listening for the data connection. | Type is port_t (Integer).                                                                                                       |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                              | Raw                        | Evaluation Conditions                                                                                                                                                                                                                                                                                                                        |
| --------------------------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `activity_id`                     | `command`                  | If "STOR", "APPE" or "STOU" then "1" (Put), <br>if "RETR" then "2" (Get), <br>if "DELE" or "RMD" then "4" (Delete), <br>if "RNFR" or "RNTO" then "5" (Rename), <br>if "LIST", "NLST" or "MLSD" then "6" (List), <br>else "99" (Other) with `activity_name` = `command`. <br>If `command` is missing then "0" (Unknown). <br>Type is Integer. |
| `type_uid`                        | `class_uid`, `activity_id` | (`class_uid` * 100) + `activity_id` <br>Type is long_t.                                                                                                                                                                                                                                                                                      |
| `connection_info.protocol_ver_id` | `id.orig_h`                | "4" for an IPv4 address, "6" for an IPv6 address. <br>Type is Integer.                                                                                                                                                                                                                                                                       |
| `status_id`                       | `reply_code`               | If 100 to 399 then "1" (Success), <br>if 400 to 599 then "2" (Failure), <br>else "0" (Unknown). <br>Type is Integer.                                                                                                                                                                                                                         |
| `type`                            | `data_channel.passive`     | If true then "passive", <br>if false then "active".                                                                                                                                                                                                                                                                                          |
| `file.path`                       | `arg`, `command`           | If `command` is "RETR", "STOR", "STOU", "APPE", "DELE", "RNFR", "RNTO", "SIZE", "MDTM", "MKD" or "RMD", and `arg` names a file or directory. <br>Remove a leading "ftp://" and host, which Zeek adds. Otherwise keep `arg` in `unmapped`.                                                                                                    |
| `file.name`                       | `arg`, `command`           | As for `file.path`. The last part of the path.                                                                                                                                                                                                                                                                                               |
| `file.type_id`                    | `command`                  | As for `file.path`. If `command` is "MKD" or "RMD" then "2" (Folder), <br>else "1" (Regular File). <br>Type is Integer.                                                                                                                                                                                                                      |
| `file.size`                       | `file_size`, `command`     | As for `file.path`. Otherwise keep `file_size` in `unmapped`: Zeek can log a file size on a command that is not about a file. <br>Type is long_t.                                                                                                                                                                                            |
| `file.mime_type`                  | `mime_type`, `command`     | As for `file.path`.                                                                                                                                                                                                                                                                                                                          |
| `file.uid`                        | `fuid`, `command`          | As for `file.path`. The same ID as in files.log.                                                                                                                                                                                                                                                                                             |
| `actor.user.name`                 | `user`                     | If `user` is not "&lt;unknown&gt;". `actor` belongs to the host profile, so also set `metadata.profiles[]` = "host".                                                                                                                                                                                                                         |
| `observables[]`                   | `id.orig_h`, `id.resp_h`   | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                                                                                                                                                                                                                                        |

### Unmapped:
| OCSF       | Raw                   | Zeek Field Description                                                                                                           |
| ---------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `unmapped` | `user`                | User name for the current FTP session. Only the placeholder "&lt;unknown&gt;", which Zeek writes before it has seen a user name. |
| `unmapped` | `arg`                 | Argument for the command if one is given. Only for commands that do not name a file or directory.                                |
| `unmapped` | `file_size`           | Size of the file if the command indicates a file transfer.                                                                       |
| `unmapped` | `mime_type`           | Sniffed mime type of file. Only for commands that do not name a file.                                                            |
| `unmapped` | `fuid`                | File unique ID. Only for commands that do not name a file.                                                                       |
| `unmapped` | `data_channel.orig_h` | The host that will be initiating the data connection.                                                                            |
| `unmapped` | `data_channel.resp_h` | The host that will be accepting the data connection.                                                                             |

Do not map `password`, or `arg` when `command` is "PASS". Zeek logs both in clear text for anonymous and guest logins.
