# Network Troubleshooting Command Reference

## Project Information

- Project: Operation Service Desk
- Author: Ali Radhi
- Date: December 21, 2026
- Platform: Microsoft Windows

## Commands Practiced

| Command | Function |
|---|---|
| ipconfig | Display basic IP configuration |
| ipconfig /all | Display detailed network configuration |
| ping | Test ICMP connectivity |
| arp -a | Display cached IP-to-MAC mappings |
| nslookup | Query DNS records |
| netsh advfirewall | Manage Windows Firewall |

## Additional Commands Under Study

| Command | Function |
|---|---|
| ipconfig /release | Release DHCP IPv4 lease |
| ipconfig /renew | Request or renew DHCP lease |
| ipconfig /flushdns | Clear local DNS cache |
| tracert | Trace the network path |
| netstat -ano | Display connections and process IDs |
| hostname | Display computer name |
| getmac | Display MAC addresses |

## Troubleshooting Methodology

1. Identify the reported problem.
2. Examine network configuration.
3. Verify default gateway connectivity.
4. Test external IP connectivity.
5. Verify DNS resolution.
6. Investigate firewall restrictions.
7. Test the proposed solution.
8. Verify results.
9. Roll back temporary diagnostic changes.
10. Document findings.

## Common Troubleshooting Scenarios

### Scenario 1 - DHCP Failure

Indicator:
An IPv4 address beginning with 169.254.

Investigation:
Check network connectivity and DHCP availability.

Relevant commands:
- ipconfig /all
- ipconfig /renew

### Scenario 2 - DNS Failure

Indicator:
External IP connectivity succeeds, but
domain name resolution fails.

Relevant commands:
- nslookup google.com
- ipconfig /flushdns

### Scenario 3 - Local Connectivity Failure

Indicator:
Two endpoints on the same subnet cannot
successfully exchange ICMP echo requests.

Relevant commands:
- ping
- arp -a
- netsh advfirewall

### Scenario 4 - External Connectivity Failure

Indicator:
The default gateway is reachable, but
external connectivity tests fail.

Investigation:
Check routing, firewall restrictions,
router connectivity, and ISP availability.

Relevant commands:
- ping 8.8.8.8
- tracert 8.8.8.8

## Security Considerations

- Avoid disabling the entire firewall.
- Apply narrowly scoped diagnostic rules.
- Verify configuration changes.
- Remove temporary firewall exceptions.
- Protect sensitive network information.
- Document troubleshooting results.

## Related Documentation

- [Network Discovery Report](../01-Network-Discovery/Network-Discovery-Report.md)
- [INC-001 Incident Report](../03-Incident-Reports/INC-001-Network-Connectivity.md)

## Conclusion

This reference supports structured network
troubleshooting and continued preparation
for IT Help Desk and technical support roles.
