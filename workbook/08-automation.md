# Phase 8. Automation

**ENCOR:** 6.1 Python, 6.2 JSON, 6.3 YANG, 6.4–6.5 REST APIs and response codes (DNA Center, vManage, RESTCONF), 6.6 EEM, 6.7 agent vs agentless tools (Ansible, Puppet, Chef, SaltStack). 4.6 NETCONF and RESTCONF
**Fortinet:** FortiOS REST API, config backups
**Devices:** Client-1 (Python, Ansible), all Cisco devices, FGT-HQ, a Catalyst 8000v in Cisco CML

All scripts live in this repo's `automation/` folder (create it). No passwords in files: read them from environment variables or a vault, and add a `.gitignore` before the first commit.

---

### Step 8.1. Python and Netmiko
- [ ] A Python virtual environment on Client-1 with Netmiko.
- [ ] An inventory file (YAML or JSON) with every Cisco device's management IP.
- [ ] Script 1: connect to every device, run a show command, save the output per device.
- [ ] Script 2: back up the running config of every device to a dated folder.
- [ ] Script 3: check every trunk carries only its planned VLANs, and print what's wrong.
- [ ] Check: the scripts handle an unreachable device without crashing.

### Step 8.2. JSON and structured output
- [ ] Parse show output into structured data (a parser library or TextFSM templates).
- [ ] Write the result to JSON. Read it back and answer: which interfaces are down?
- [ ] Write down JSON data types and how they map to Python types.

### Step 8.3. Ansible
- [ ] Ansible on Client-1 with the Cisco IOS collection. Inventory with groups (core, access, edge).
- [ ] Playbook 1: gather facts and print versions.
- [ ] Playbook 2: push NTP and syslog settings to every device (idempotent: a second run changes nothing).
- [ ] Playbook 3: config backup.
- [ ] Write down agent vs agentless (Ansible and Salt-SSH vs Puppet and Chef), push vs pull.

### Step 8.4. EEM
- [ ] An EEM applet on a core: when an uplink goes down, log a custom message and capture some show output to flash.
- [ ] An EEM applet on a timer: save the config every night.
- [ ] Check: trigger each applet and find its output.

### Step 8.5. NETCONF and YANG (Catalyst 8000v in CML)
- [ ] Enable NETCONF on the Cat8000v.
- [ ] From Client-1, use a Python NETCONF client to get the capabilities and the interface config.
- [ ] Change an interface description with an edit-config, then verify it on the CLI.
- [ ] Write down the YANG model you used (IETF vs native), and the NETCONF datastores (running, candidate, startup).

### Step 8.6. RESTCONF
- [ ] Enable RESTCONF on the Cat8000v.
- [ ] GET the interfaces in JSON with curl or Python requests.
- [ ] PATCH an interface description, then DELETE a loopback you created.
- [ ] Record the HTTP response code for each call. Cause a 401, a 404 and a 400 on purpose and write down what each means.
- [ ] Write down NETCONF vs RESTCONF (SSH vs HTTPS, XML vs JSON or XML, operations vs HTTP verbs).

### Step 8.7. FortiOS REST API
- [ ] A REST API admin on FGT-HQ with a read-only profile and trusted hosts limited to Client-1.
- [ ] Python: read the firewall policies and the routing table.
- [ ] Python: back up the FortiGate config to Client-1.
- [ ] Check: the API token doesn't appear in your scripts or in git.

### Step 8.8. Controller APIs (theory or sandbox)
- [ ] Use Cisco DevNet's always-on sandboxes (Catalyst Center and SD-WAN vManage) to call one read API each: get a token, list devices.
- [ ] Write down the authentication flow and response format for each.

**Done when:** your scripts back up every device, Ansible pushes a change idempotently, and you can make NETCONF, RESTCONF and FortiOS API calls and explain the response codes.
