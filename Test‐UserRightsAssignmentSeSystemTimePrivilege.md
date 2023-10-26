# Test-UserRightsAssignmentSeSystemTimePrivilege

## SYNOPSIS

2.2.11 Ensure 'Change the system time' is set to 'Administrators, LOCAL SERVICE'

## DESCRIPTION

This policy setting determines which users and groups can change the time and date on the internal clock of the computers in your environment. Users who are assigned this user right can affect the appearance of event logs. When a computer's time setting is changed, logged events reflect the new time, not the actual time that the events occurred.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeSystemTimePrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.11    (L1) Ensure 'Change the system time' is set to 'Administrators, LOCAL SERVICE'                      Group Policy Settings     True
```
