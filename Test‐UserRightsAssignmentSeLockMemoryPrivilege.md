# Test-UserRightsAssignmentSeLockMemoryPrivilege

## SYNOPSIS

2.2.35 Ensure 'Lock pages in memory' is set to 'No One'

## DESCRIPTION

This policy setting allows a process to keep data in physical memory, which prevents the system from paging the data to virtual memory on disk. If this user right is assigned, significant degradation of system performance can occur.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeLockMemoryPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.35    (L1) Ensure 'Lock pages in memory' is set to 'No One'                                               Group Policy Settings     True
```
