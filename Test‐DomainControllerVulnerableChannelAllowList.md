# Test-DomainControllerVulnerableChannelAllowList

## SYNOPSIS

2.3.5.2 (L1) Ensure 'Domain controller: Allow vulnerable Netlogon secure channel connections' is set to 'Not Configured' (DC Only)

## DESCRIPTION

This security setting determines whether the domain controller bypasses secure RPC for Netlogon secure channel connections for specified machine accounts.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DomainControllerVulnerableChannelAllowList
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.5.2   (L1) Ensure 'Domain controller: Allow vulnerable Netlogon secure channel connections' is set to ... Group Policy Settings     True
```
