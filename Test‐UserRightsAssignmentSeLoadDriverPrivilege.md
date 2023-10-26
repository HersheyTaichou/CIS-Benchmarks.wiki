# Test-UserRightsAssignmentSeLoadDriverPrivilege

## SYNOPSIS

2.2.34 Ensure 'Load and unload device drivers' is set to 'Administrators'

## DESCRIPTION

This policy setting allows users to dynamically load a new device driver on a system. An attacker could potentially use this capability to install malicious code that appears to be a device driver. This user right is required for users to add local printers or printer drivers in Windows Vista.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeLoadDriverPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.34    (L1) Ensure 'Load and unload device drivers' is set to 'Administrators'                             Group Policy Settings     True
```
