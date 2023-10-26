# Test-UserRightsAssignmentSeShutdownPrivilege

## SYNOPSIS

2.2.46 Ensure 'Shut down the system' is set to 'Administrators'

## DESCRIPTION

This policy setting determines which users who are logged on locally to the computers in your environment can shut down the operating system with the Shut Down command. Misuse of this user right can result in a denial of service condition.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeShutdownPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.46    (L1) Ensure 'Shut down the system' is set to 'Administrators'                                       Group Policy Settings     True
```
