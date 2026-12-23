# Event Dossier: Zeek smtp.log
### Summary:
- **Description**: Translates a Zeek smtp.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/email_activity
  - https://docs.zeek.org/en/master/logs/smtp.html
  - https://docs.zeek.org/en/master/scripts/base/protocols/smtp/main.zeek.html#type-SMTP::Info

### OCSF Version: v1.10.0

Leave out an OCSF field when its raw field is missing. The sample files hold two events.

### Static value mapping:
| OCSF field                     | Value    | Type    |
| ------------------------------ | -------- | ------- |
| `metadata.version`             | "1.10.0" |         |
| `metadata.product.name`        | "Zeek"   |         |
| `metadata.product.vendor_name` | "Zeek"   |         |
| `category_uid`                 | 4        | Integer |
| `class_uid`                    | 4009     | Integer |
| `severity_id`                  | 1        | Integer |
| `activity_id`                  | 1 (Send) | Integer |
| `type_uid`                     | 400901   | Long    |
| `direction_id`                 | 0        | Integer |
| `protocol_name`                | "SMTP"   |         |

### Direct field mapping:
| OCSF                             | Raw                | Zeek Field Description                               | Notes                                                                                                                           |
| -------------------------------- | ------------------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `time`                           | `ts`               | Time when the message was first seen.                | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.original_time`         | `ts`               | Time when the message was first seen.                | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                               |
| `metadata.logged_time`           | `_write_ts`        | Time when the log entry was written to disk.         | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                  |
| `metadata.loggers[].logged_time` | `_write_ts`        | Time when the log entry was written to disk.         | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`. |
| `metadata.loggers[].name`        | `_system_name`     | Name of the sensor that wrote the log entry.         |                                                                                                                                 |
| `metadata.log_name`              | `_path`            | Log name.                                            |                                                                                                                                 |
| `src_endpoint.ip`                | `id.orig_h`        | The originator's IP address.                         | Type is ip_t.                                                                                                                   |
| `src_endpoint.port`              | `id.orig_p`        | The originator's port number.                        | Type is port_t (Integer).                                                                                                       |
| `dst_endpoint.ip`                | `id.resp_h`        | The responder's IP address.                          | Type is ip_t.                                                                                                                   |
| `dst_endpoint.port`              | `id.resp_p`        | The responder's port number.                         | Type is port_t (Integer).                                                                                                       |
| `metadata.correlation_uid`       | `uid`              | Unique ID of the connection.                         | The same `uid` as in conn.log and other Zeek logs. `email_activity` has no `connection_info`.                                   |
| `command`                        | `helo`             | Contents of the Helo header.                         | Not `smtp_hello`, which is deprecated.                                                                                          |
| `email.from_mailbox`             | `from`             | Contents of the From header.                         | The whole header, with the display name.                                                                                        |
| `email.to_mailboxes[]`           | `to`               | Contents of the To header.                           | One entry for each recipient, with the display name.                                                                            |
| `email.cc_mailboxes[]`           | `cc`               | Contents of the CC header.                           | One entry for each recipient, with the display name.                                                                            |
| `email.reply_to_mailboxes[]`     | `reply_to`         | Contents of the ReplyTo header.                      | With the display name.                                                                                                          |
| `email.subject`                  | `subject`          | Contents of the Subject header.                      |                                                                                                                                 |
| `email.message_uid`              | `msg_id`           | Contents of the MsgID header.                        |                                                                                                                                 |
| `email.x_originating_ip[]`       | `x_originating_ip` | Contents of the X-Originating-IP header.             | Type is ip_t.                                                                                                                   |
| `email.urls[].url_string`        | `urls`             | The URLs in the body of the message.                 | One entry for each URL.                                                                                                         |
| `status_detail`                  | `last_reply`       | The last message that the server sent to the client. |                                                                                                                                 |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                              | Raw                      | Evaluation Conditions                                                                                                                                                                                                             |
| --------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `from`                            | `mailfrom`               | The address alone, without a display name or angle brackets. <br>Type is email_t, which needs a dot in the domain. Otherwise keep `mailfrom` in `unmapped`. <br>The envelope sender. Not `email.smtp_from`, which is deprecated.  |
| `to[]`                            | `rcptto`                 | The address alone, without a display name or angle brackets. <br>Type is email_t, which needs a dot in the domain. Otherwise keep the entry in `unmapped`. <br>The envelope recipients. Not `email.smtp_to`, which is deprecated. |
| `email.from`                      | `from`, `mailfrom`       | The address alone, without a display name or angle brackets. <br>Type is email_t, which needs a dot in the domain. <br>If the From header was not seen, use the envelope sender.                                                  |
| `email.to[]`                      | `to`, `rcptto`           | The address alone, without a display name or angle brackets. <br>Type is email_t, which needs a dot in the domain. <br>If the To header was not seen, use the envelope recipients.                                                |
| `email.cc[]`                      | `cc`                     | The address alone, without a display name or angle brackets. <br>Type is email_t, which needs a dot in the domain.                                                                                                                |
| `email.reply_to_list[]`           | `reply_to`               | The address alone, without a display name or angle brackets. <br>Type is email_t, which needs a dot in the domain.                                                                                                                |
| `src_endpoint.intermediate_ips[]` | `path`                   | If `path` has more than two entries: the third and later ones, which come from the Received headers. The first two are the server and the client. <br>Type is ip_t.                                                               |
| `status_code`                     | `last_reply`             | The three digits at the start.                                                                                                                                                                                                    |
| `status_id`                       | `last_reply`             | If the code is 200 to 299 then "1" (Success), <br>if 400 to 599 then "2" (Failure), <br>else "0" (Unknown). <br>Type is Integer.                                                                                                  |
| `observables[]`                   | `id.orig_h`, `id.resp_h` | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                                                                                                                             |
| `observables[]`                   | `from`, `mailfrom`       | `name` = "email.from", `type_id` = "5" (Email Address), `value` = the address.                                                                                                                                                    |

### Unmapped:
| OCSF       | Raw               | Zeek Field Description                                                                                                      |
| ---------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `unmapped` | `trans_depth`     | A count to represent the depth of this message transaction in a single connection where multiple messages were transferred. |
| `unmapped` | `date`            | Contents of the Date header. The sender writes it, so it is not a reliable time.                                            |
| `unmapped` | `in_reply_to`     | Contents of the In-Reply-To header.                                                                                         |
| `unmapped` | `first_received`  | Contents of the first Received header.                                                                                      |
| `unmapped` | `second_received` | Contents of the second Received header.                                                                                     |
| `unmapped` | `user_agent`      | Value of the User-Agent header from the client.                                                                             |
| `unmapped` | `tls`             | Indicates that the connection has switched to using TLS.                                                                    |
| `unmapped` | `fuids`           | An ordered vector of file unique IDs seen attached to the message.                                                          |
| `unmapped` | `is_webmail`      | Indicates if the message was sent through a webmail interface.                                                              |
| `unmapped` | `domains`         | The domains of the URLs in the message.                                                                                     |

`email` is required, and needs `email.from` or `email.to`. So do not map a record without a usable address. There are two kinds:
- None of `mailfrom`, `rcptto`, `from` and `to` is present. Zeek writes such a record when a session holds no message that it can read, for example because the session switched to TLS.
- Every address lacks a dot in its domain, such as `root@localhost`. OCSF's `email_t` does not accept those.
