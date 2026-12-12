# DNS Server Configuration

## Lab Overview
- Date: December 11, 2026
- Platform: uCertify
- Environment: Windows simulation
- Score: 100%

## Objective
Manually configure and verify DNS server settings on a Windows network adapter.

## Tasks Completed
- Accessed network adapter properties.
- Configured IPv4 network settings.
- Set preferred DNS server to 192.168.137.1.
- Set alternate DNS server to 8.8.8.8.
- Verified DNS settings using PowerShell.

## PowerShell Command
```powershell
Get-DnsClientServerAddress -InterfaceAlias "Type A"
```

## Skills Demonstrated
- DNS server configuration
- Windows network administration
- PowerShell troubleshooting
- Network configuration verification

## Results
Successfully completed all three lab objectives with a score of 100%.
