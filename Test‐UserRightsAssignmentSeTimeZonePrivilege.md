# Test-UserRightsAssignmentSeTimeZonePrivilege

## SYNOPSIS

2.2.12 Ensure 'Change the time zone' is set to 'Administrators, LOCAL SERVICE'

## DESCRIPTION

This setting determines which users can change the time zone of the computer. This ability holds no great danger for the computer and may be useful for mobile workers.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeTimeZonePrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.12    (L1) Ensure 'Change the time zone' is set to 'Administrators, LOCAL SERVICE'                        Group Policy Settings     True
```
