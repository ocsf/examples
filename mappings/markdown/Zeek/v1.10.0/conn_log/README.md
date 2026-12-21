# Event Dossier: Zeek conn.log
### Summary:
- **Description**: Translates a Zeek conn.log to OCSF.

- **Event References**:
  - https://schema.ocsf.io/1.10.0/classes/network_activity
  - https://docs.zeek.org/en/master/logs/conn.html
  - https://docs.zeek.org/en/master/scripts/base/protocols/conn/main.zeek.html#type-Conn::Info

### OCSF Version: v1.10.0

Leave out an OCSF field when its raw field is missing. Zeek omits `duration`, `orig_bytes` and `resp_bytes` when the duration is zero, such as for a single unanswered packet.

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
| `traffic.timespan.type_id`     | 1 (Milliseconds)                                       | Integer |

### Direct field mapping:
| OCSF                                 | Raw             | Zeek Field Description                                       | Notes                                                                                                                                                          |
| ------------------------------------ | --------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `time`                               | `ts`            | Time of the first packet.                                    | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                                                 |
| `traffic.start_time`                 | `ts`            | Time of the first packet.                                    | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>Not the top-level `start_time`, which OCSF 1.10.0 keeps for aggregate events (`count` > 1). |
| `metadata.original_time`             | `ts`            | Time of the first packet.                                    | Unchanged, as a string. Keeps the microseconds that `time` drops.                                                                                              |
| `metadata.logged_time`               | `_write_ts`     | Time when the log entry was written to disk.                 | Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                                                 |
| `metadata.loggers[].logged_time`     | `_write_ts`     | Time when the log entry was written to disk.                 | Convert to epoch milliseconds. <br>Type is timestamp_t (Long). <br>The last logger's value should match `metadata.logged_time`.                                |
| `metadata.loggers[].name`            | `_system_name`  | Name of the sensor that wrote the log entry.                 |                                                                                                                                                                |
| `network_observation_point.name`     | `_system_name`  | Name of the sensor that wrote the log entry.                 |                                                                                                                                                                |
| `network_observation_point.vlan_uid` | `vlan`          | The outer VLAN for this connection, if applicable.           | Type is string_t. <br>This is the VLAN where the sensor saw the traffic. Without `_system_name`, leave `vlan` in `unmapped`.                                   |
| `metadata.log_name`                  | `_path`         | Log name.                                                    |                                                                                                                                                                |
| `connection_info.uid`                | `uid`           | Unique ID of the connection.                                 | Not `metadata.uid`, which OCSF 1.10.0 defines as the ID of the OCSF event itself. Other Zeek logs repeat this `uid`.                                           |
| `connection_info.community_uid`      | `community_id`  | The Community ID.                                            |                                                                                                                                                                |
| `connection_info.flag_history`       | `history`       | The state history of the connection as a string of letters.  |                                                                                                                                                                |
| `connection_info.protocol_name`      | `proto`         | The transport layer protocol of the connection.              |                                                                                                                                                                |
| `src_endpoint.ip`                    | `id.orig_h`     | The originator's IP address.                                 | Type is ip_t.                                                                                                                                                  |
| `src_endpoint.mac`                   | `orig_l2_addr`  | Link-layer address of the originator, if available.          | Type is mac_t.                                                                                                                                                 |
| `src_endpoint.location.country`      | `orig_cc`       | Country code for GeoIP lookup of the originating IP address. |                                                                                                                                                                |
| `dst_endpoint.ip`                    | `id.resp_h`     | The responder's IP address.                                  | Type is ip_t.                                                                                                                                                  |
| `dst_endpoint.mac`                   | `resp_l2_addr`  | Link-layer address of the responder, if available.           | Type is mac_t.                                                                                                                                                 |
| `dst_endpoint.location.country`      | `resp_cc`       | Country code for GeoIP lookup of the responding IP address.  |                                                                                                                                                                |
| `app_protocol_name`                  | `service`       | A comma-separated list of confirmed protocols.               | Unchanged. Not `app_name`, which is for applications such as YouTube.                                                                                          |
| `status_code`                        | `conn_state`    | The connection state.                                        | Type is string_t.                                                                                                                                              |
| `traffic.timespan.duration`          | `duration`      | How long the connection lasted, in seconds.                  | Convert to whole milliseconds. <br>Type is long_t. <br>Not the top-level `duration`, which OCSF 1.10.0 keeps for aggregate events (`count` > 1).               |
| `traffic.bytes_in`                   | `resp_ip_bytes` | Number of IP level bytes that the responder sent.            | Type is long_t.                                                                                                                                                |
| `traffic.bytes_out`                  | `orig_ip_bytes` | Number of IP level bytes that the originator sent.           | Type is long_t.                                                                                                                                                |
| `traffic.bytes_missed`               | `missed_bytes`  | The number of bytes missed in content gaps.                  | Type is long_t. <br>Zeek counts missing payload only, so this can be lower than the IP level count that OCSF 1.10.0 describes.                                 |
| `traffic.packets_in`                 | `resp_pkts`     | Number of packets that the responder sent.                   | Type is long_t.                                                                                                                                                |
| `traffic.packets_out`                | `orig_pkts`     | Number of packets that the originator sent.                  | Type is long_t.                                                                                                                                                |

### Conditional mapping:
Fields described here are subject to dynamic mappings contingent on a conditional evaluation of source data.
| OCSF                              | Raw                                          | Evaluation Conditions                                                                                                                                                                                                                |
| --------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `activity_id`                     | `proto`, `conn_state`                        | See the connection state table below. <br>Type is Integer.                                                                                                                                                                           |
| `status_id`                       | `proto`, `conn_state`                        | See the connection state table below. <br>Type is Integer.                                                                                                                                                                           |
| `type_uid`                        | `class_uid`, `activity_id`                   | (`class_uid` * 100) + `activity_id` <br>Type is long_t.                                                                                                                                                                              |
| `initiator_id`                    | `proto`, `conn_state`                        | If `proto` is "tcp" and `conn_state` is "OTH" then "0" (Unknown), because Zeek did not see how the connection began, <br>else "1" (Source Endpoint). <br>Type is Integer.                                                            |
| `connection_info.direction_id`    | `local_orig`, `local_resp`                   | If only `local_resp` is true then "1" (Inbound), <br>if only `local_orig` is true then "2" (Outbound), <br>if both are true then "3" (Lateral), <br>else "0" (Unknown), and leave the two fields in `unmapped`. <br>Type is Integer. |
| `connection_info.protocol_num`    | `ip_proto`, `proto`                          | Use `ip_proto` if present, <br>else "tcp" is "6", "udp" is "17", and "icmp" is "1" for IPv4 or "58" for IPv6. <br>Type is Integer.                                                                                                   |
| `connection_info.protocol_ver_id` | `id.orig_h`                                  | "4" for an IPv4 address, "6" for an IPv6 address. <br>Type is Integer.                                                                                                                                                               |
| `src_endpoint.port`               | `id.orig_p`                                  | If `proto` is not "icmp". For ICMP this field holds the message type, see `connection_info.icmp_type`. <br>Type is port_t (Integer).                                                                                                 |
| `dst_endpoint.port`               | `id.resp_p`                                  | If `proto` is not "icmp". For ICMP this field holds the type of the matching reply, or the message code. <br>Type is port_t (Integer).                                                                                               |
| `connection_info.icmp_type`       | `id.orig_p`                                  | If `proto` is "icmp". <br>Type is Integer.                                                                                                                                                                                           |
| `traffic.data_bytes_in`           | `resp_bytes`                                 | If `proto` is "tcp" or "udp". OCSF leaves the data byte counts unset for ICMP. <br>Type is long_t.                                                                                                                                   |
| `traffic.data_bytes_out`          | `orig_bytes`                                 | If `proto` is "tcp" or "udp". <br>Type is long_t.                                                                                                                                                                                    |
| `traffic.data_bytes`              | `resp_bytes`, `orig_bytes`                   | If `proto` is "tcp" or "udp": `resp_bytes` + `orig_bytes` <br>Type is long_t.                                                                                                                                                        |
| `traffic.bytes`                   | `resp_ip_bytes`, `orig_ip_bytes`             | `resp_ip_bytes` + `orig_ip_bytes` <br>Type is long_t.                                                                                                                                                                                |
| `traffic.packets`                 | `resp_pkts`, `orig_pkts`                     | `resp_pkts` + `orig_pkts` <br>Type is long_t.                                                                                                                                                                                        |
| `traffic.end_time`                | `ts`, `duration`                             | If `duration` is present: `ts` + `duration`. Convert to epoch milliseconds. <br>Type is timestamp_t (Long).                                                                                                                          |
| `src_endpoint.hostname`           | `id.orig_h_name.vals`                        | The first name, if any.                                                                                                                                                                                                              |
| `dst_endpoint.hostname`           | `id.resp_h_name.vals`                        | The first name, if any.                                                                                                                                                                                                              |
| `enrichments[]`                   | `id.orig_h_name.vals`, `id.orig_h_name.src`  | If there are names: `name` = "src_endpoint.ip", `value` = `id.orig_h`, `type` = "hostname", <br>`data.hostnames[]` = `id.orig_h_name.vals`, `provider` = `id.orig_h_name.src`.                                                       |
| `enrichments[]`                   | `id.resp_h_name.vals`, `id.resp_h_name.src`  | If there are names: `name` = "dst_endpoint.ip", `value` = `id.resp_h`, `type` = "hostname", <br>`data.hostnames[]` = `id.resp_h_name.vals`, `provider` = `id.resp_h_name.src`.                                                       |
| `observables[]`                   | `id.orig_h`, `id.resp_h`                     | `name` = "src_endpoint.ip" or "dst_endpoint.ip", `type_id` = "2" (IP Address), `value` = the address.                                                                                                                                |
| `observables[]`                   | `id.orig_h_name.vals`, `id.resp_h_name.vals` | `name` = "src_endpoint.hostname" or "dst_endpoint.hostname", `type_id` = "1" (Hostname), `value` = the first name.                                                                                                                   |

#### Connection state:
Zeek also sets `conn_state` for UDP, where it only tells which sides sent packets, so the mapping depends on `proto`.
| `proto`        | `conn_state`       | Meaning                                                                               | `activity_id` | `status_id` |
| -------------- | ------------------ | ------------------------------------------------------------------------------------- | ------------- | ----------- |
| `tcp`          | `SF`               | Normal establishment and termination.                                                 | 2 (Close)     | 1 (Success) |
| `tcp`          | `S1`, `S2`, `S3`   | Established and not terminated, or closed by one side only.                           | 6 (Traffic)   | 1 (Success) |
| `tcp`          | `S0`               | Connection attempt seen, no reply.                                                    | 4 (Fail)      | 2 (Failure) |
| `tcp`          | `REJ`              | Connection attempt rejected.                                                          | 5 (Refuse)    | 2 (Failure) |
| `tcp`          | `RSTO`, `RSTR`     | Originator aborted an established connection with a RST, or the responder sent a RST. | 3 (Reset)     | 0 (Unknown) |
| `tcp`          | `RSTOS0`           | Originator sent a SYN and then a RST, no SYN-ACK seen.                                | 3 (Reset)     | 2 (Failure) |
| `tcp`          | `RSTRH`            | Responder sent a SYN-ACK and then a RST, no SYN seen.                                 | 3 (Reset)     | 0 (Unknown) |
| `tcp`          | `SH`, `SHR`        | One side opened and closed, the other side was not seen.                              | 2 (Close)     | 0 (Unknown) |
| `tcp`          | `OTH`              | No SYN seen, just midstream traffic.                                                  | 6 (Traffic)   | 0 (Unknown) |
| `udp`          | `SF`               | Both sides sent packets.                                                              | 6 (Traffic)   | 1 (Success) |
| `udp`          | `S0`, `SHR`, `OTH` | Only one side, or neither, sent packets.                                              | 6 (Traffic)   | 0 (Unknown) |
| `icmp`, others | `OTH`              | Zeek reports `OTH` for every other protocol.                                          | 6 (Traffic)   | 0 (Unknown) |

### Unmapped:
| OCSF       | Raw              | Zeek Field Description                                                                        |
| ---------- | ---------------- | --------------------------------------------------------------------------------------------- |
| `unmapped` | `app`            | Application names seen in the connection.                                                     |
| `unmapped` | `tunnel_parents` | If this connection was over a tunnel, the uid values of any encapsulating parent connections. |
| `unmapped` | `inner_vlan`     | The inner VLAN for this connection, if applicable.                                            |
| `unmapped` | `orig_bytes`     | Payload bytes the originator sent, for protocols other than TCP and UDP.                      |
| `unmapped` | `resp_bytes`     | Payload bytes the responder sent, for protocols other than TCP and UDP.                       |

The raw sample comes from a Corelight sensor. As in v1.4.0, this mapping leaves out the Corelight-specific fields `corelight_shunted`, `pcr`, `spcap.*` and `suri_ids`.
