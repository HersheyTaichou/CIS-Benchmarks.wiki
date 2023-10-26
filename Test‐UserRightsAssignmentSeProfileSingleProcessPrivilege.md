# Test-UserRightsAssignmentSeProfileSingleProcessPrivilege

## SYNOPSIS

2.2.42 Ensure 'Profile single process' is set to 'Administrators'

## DESCRIPTION

This policy setting determines which users can use tools to monitor the performance of non-system processes. Typically, you do not need to configure this user right to use the Microsoft Management Console (MMC) Performance snap-in. However, you do need this user right if System Monitor is configured to collect data using Windows Management Instrumentation (WMI). Restricting the Profile single process user right prevents intruders from gaining additional information that could be used to mount an attack on the system.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeProfileSingleProcessPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.42    (L1) Ensure 'Profile single process' is set to 'Administrators'                                     Group Policy Settings     True
```
