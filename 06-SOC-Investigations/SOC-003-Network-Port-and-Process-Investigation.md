# SOC-003 — Network port and process investigation

**Operation Service Desk | December 24, 2026 | Ali Radhi**

| Field | Value |
|---|---|
| Investigation type | Endpoint network activity / service validation |
| Trigger | Open-port discovery during a home-lab exercise |
| Environment | Two authorized physical Windows computers on a private LAN |
| Primary asset | Desktop running Splunk |
| Validation asset | HP Windows laptop |
| Disposition | Expected application activity within the observed scope |
| Status | Investigation documented; additional exposure validation optional |

## Objective

I wanted to understand what ports were listening on my desktop and learn how to determine whether a service was expected or suspicious. I used the process ID (PID), executable location, digital signature, parent process and connection state to investigate port 5432, then tested connectivity from a second computer. This was a defensive home-lab exercise, not a response to a real security alert.

## 1. Identify listening ports

From an elevated Command Prompt on the physical desktop:

```cmd
netstat -ano | findstr LISTENING
```

The output showed multiple listening TCP ports. The selected findings below were correlated with process names using `tasklist`.

| Local bind address | TCP port | PID at collection | Observed process |
|---|---:|---:|---|
| 0.0.0.0 | 5432 | 18576 | postgres.exe |
| 0.0.0.0 | 8000 | 5604 | splunkd.exe |
| 0.0.0.0 | 8089 | 5604 | splunkd.exe |
| 0.0.0.0 | 9997 | 5604 | splunkd.exe |

A bind to 0.0.0.0 indicates a listener on all local IPv4 interfaces; it does not establish whether the host firewall, router or another network control permits connections. The three Splunk ports were correlated with their owning process, not individually tested for reachability.

## 2. Correlate the port with its process

```cmd
tasklist /fi "PID eq 5604"
tasklist /fi "PID eq 18576"
```

PID 5604 returned `splunkd.exe` and PID 18576 returned `postgres.exe`, both in the Services session.

To locate the executable, I invoked PowerShell from CMD:

```cmd
powershell -command "Get-Process -Id 18576 | Select-Object Name,Path"
```

Observed path:

```text
C:\Program Files\Splunk\bin\postgres.exe
```

The installation path was consistent with a Splunk component; the process name alone was not sufficient evidence of legitimacy.

## 3. Validate the digital signature

```cmd
powershell -command "Get-AuthenticodeSignature 'C:\Program Files\Splunk\bin\postgres.exe' | Format-List Status,SignerCertificate"
```

| Field | Observed value |
|---|---|
| Status | Valid |
| Certificate subject organization | Splunk LLC |
| Certificate issuer organization | DigiCert, Inc. |
| Executable checked | postgres.exe under the Splunk installation |

A valid Authenticode signature supports the file's provenance and integrity at the time of the check. It does not establish that every action of the process is benign. No separate hash-baseline comparison or signature check of the parent executable was performed.

## 4. Identify the parent process

```cmd
powershell -command "Get-CimInstance Win32_Process -Filter 'ProcessId=18576' | Select-Object Name,ProcessId,ParentProcessId"
tasklist /fi "PID eq 5284"
```

The reported parent PID was 5284; `tasklist` returned `splunk-supervisor.exe`.

```mermaid
flowchart TD
    P["splunk-supervisor.exe | PID 5284"]
    C["postgres.exe | PID 18576"]
    L["TCP 5432 | IPv4 listener"]
    P -->|Reported parent of| C
    C -->|Owns| L
```

This was a live process lookup, not a historical process-creation event. PIDs are time-specific and may be reused.

## 5. Review established network connections

```cmd
netstat -ano | findstr 18576
```

| Connection state | Local endpoint | Remote endpoint | Count |
|---|---|---|---:|
| LISTENING | 0.0.0.0:5432 | Not applicable | 1 |
| ESTABLISHED | 127.0.0.1:5432 | 127.0.0.1:55905, 56712, 61382, 61389, 64535 | 5 |

At collection, all five established TCP entries for this PID used the local loopback interface. No external established connection was visible in this filtered output. This was a point-in-time observation, not continuous monitoring.

## 6. Test LAN reachability from a separate computer

On the HP laptop, connected over Wi-Fi, I ran the PowerShell connectivity test against the desktop's LAN address. The exact home-network address is withheld in public documentation.

```powershell
Test-NetConnection <desktop-LAN-IP> -Port 5432
```

| Field | Result |
|---|---|
| Remote port | 5432 |
| Source interface | Wi-Fi |
| PingSucceeded | False; timed out |
| TcpTestSucceeded | False |

An earlier attempt to run this PowerShell cmdlet directly in CMD was unsuccessful. I used Windows PowerShell on the second physical endpoint to complete the test. I also corrected a mistyped tasklist filter (`/gi` to `/fi`) while resolving the parent PID.

The TCP connection failed from the laptop. Because ICMP also timed out, the result does **not** independently establish that Windows Firewall blocked this particular port. Other network controls or a general connectivity issue could explain the failed test. No inbound firewall rule, router forwarding, internet-facing reachability, or other source network was tested. No firewall or service settings were changed.

## Assessment and disposition

The observed executable name, Splunk installation location, valid Splunk LLC signature, reported Splunk parent process and five local connections are consistent with expected application activity. No evidence of malicious activity was identified in this limited review. No containment, service interruption or remediation was identified as necessary.

The application binds port 5432 on all local IPv4 interfaces. If remote database access is not required, review the application's supported bind configuration and effective inbound firewall rules before making any change. Verify the desktop's current address and basic LAN connectivity before attributing the failed TCP test to a firewall. This would be a separate, controlled validation.

## Evidence

[Seven redacted terminal records](../08-Evidence-Screenshots/SOC-003-Redacted-Evidence.pdf) document listener enumeration, process correlation, executable path, signature, parent PID, live connections and the independent laptop connectivity test.

Original photographs are retained privately. Public evidence includes only relevant terminal output, with personal backgrounds, desktop icons and household addresses excluded or irreversibly redacted.
