# Clinic reception: keep the booking gateway stable

Reception must reach a synthetic booking page when the preferred gateway goes offline. Both routers participate in HSRP groups 10 and 20 with preemption. R1 has priority 110 and R2 priority 100.

**Observed outcome.** R1 was active in both groups. With both R1 LAN interfaces down, R2 took both virtual IPs. PC1 retrieved the booking marker and neither host changed its gateway. R1 preempted on restoration and was active after reopening.

[RFC 2281](https://www.rfc-editor.org/rfc/rfc2281.html) describes HSRP’s virtual router and active/standby roles. The experiment tracks both LANs, not just one side.

## Reading the topology

![Reception PC1 is on the left and SRV1 on the right. Each switch connects to both routers. The physical interfaces end in .2 or .3; the two virtual gateways end in .1.](evidence/topology.png)

Reception PC1 is on the left and SRV1 on the right. Each switch connects to both routers. The physical interfaces end in .2 or .3; the two virtual gateways end in .1.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0 10.7.10.2/24; G0/1 10.7.20.2/24 | — |
| R2 | G0/0 10.7.10.3/24; G0/1 10.7.20.3/24 | — |
| PC1 | F0 10.7.10.11/24 | 10.7.10.1 |
| SRV1 | F0 10.7.20.10/24 | 10.7.20.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | SW1 G0/1 | straight |
| R1 G0/1 | SW2 G0/1 | straight |
| R2 G0/0 | SW1 G0/2 | straight |
| R2 G0/1 | SW2 G0/2 | straight |
| SW1 F0/1 | PC1 F0 | straight |
| SW2 F0/1 | SRV1 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/). Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. Python derives the address plan with strict IPv4 network arithmetic. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (6 devices, 6 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-07-SRV1</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports. Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_cli {"device":"R1","commands":["enable","show standby brief"]}
pt_cli {"device":"R2","commands":["enable","show standby brief"]}
pt_host_command {"device":"PC1","command":"ipconfig /all"}
pt_host_command {"device":"SRV1","command":"ipconfig /all"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.7.20.10"}
pt_web_browser {"device":"PC1","url":"http://10.7.20.10","timeout":10}
```

Wait until both groups agree on the active router. Initial snapshots can show transient active or speak states. Compare `ipconfig /all` on PC1 and SRV1 and the HTTP body during each phase. Never substitute a physical IP for the virtual gateway.

### Fail and recover

Run the fault commands below, advancing simulated time with `pt_fast_forward {}` after shutdown until the indicated state is visible. Use the recovery block even if a probe fails. Do not save during the outage.

```text
pt_cli {"device":"R1","commands":["enable","configure terminal","interface GigabitEthernet0/0","shutdown","exit","interface GigabitEthernet0/1","shutdown","exit","end"]}
pt_cli {"device":"R1","commands":["enable","show ip interface brief"]}
pt_cli {"device":"R1","commands":["enable","show standby brief"]}
pt_cli {"device":"R2","commands":["enable","show standby brief"]}
pt_host_command {"device":"PC1","command":"ipconfig /all"}
pt_host_command {"device":"SRV1","command":"ipconfig /all"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.7.20.10"}
pt_web_browser {"device":"PC1","url":"http://10.7.20.10","timeout":4}
```

Restore in a finally block, advance time again and repeat the normal checks:

```text
pt_cli {"device":"R1","commands":["enable","configure terminal","interface GigabitEthernet0/0","no shutdown","exit","interface GigabitEthernet0/1","no shutdown","exit","end"]}
pt_cli {"device":"R1","commands":["enable","show ip interface brief"]}
pt_cli {"device":"R1","commands":["enable","show standby brief"]}
pt_cli {"device":"R2","commands":["enable","show standby brief"]}
pt_host_command {"device":"PC1","command":"ipconfig /all"}
pt_host_command {"device":"SRV1","command":"ipconfig /all"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.7.20.10"}
pt_web_browser {"device":"PC1","url":"http://10.7.20.10","timeout":4}
```

### Rebuild the editable diagram

The saved project already includes the reception story, gateway ownership sequence and both virtual IP labels. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. State labels describe the expected sequence, not live telemetry; update them when changing the intent.

Layout inspiration: [redundant campus paths](https://github.com/Jayasree232006/University-Campus-Network/blob/HEAD/network-topology.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, R2, SW1, SW2. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-07-clinic-hsrp")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. The test covers two administratively down LAN interfaces, not upstream failure detection. No patient information, production clinical system or availability SLA is involved.
