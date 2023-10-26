# Test-UserRightsAssignmentSeTcbPrivilege

## SYNOPSIS

2.2.4 Ensure 'Act as part of the operating system' is set to 'No One'

## DESCRIPTION

This policy setting allows a process to assume the identity of any user and thus gain access to the resources that the user is authorized to access.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeTcbPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.4     (L1) Ensure 'Act as part of the operating system' is set to 'No One'                                Group Policy Settings     True
```
