# Test-UserRightsAssignmentSeSystemProfilePrivilege

## SYNOPSIS

2.2.43 Ensure 'Profile system performance' is set to 'Administrators, NT SERVICE\WdiServiceHost'

## DESCRIPTION

This policy setting allows users to use tools to view the performance of different system processes, which could be abused to allow attackers to determine a system's active processes and provide insight into the potential attack surface of the computer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeSystemProfilePrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.43    (L1) Ensure 'Profile system performance' is set to 'Administrators, NT SERVICE\WdiServiceHost'      Group Policy Settings     True
```
