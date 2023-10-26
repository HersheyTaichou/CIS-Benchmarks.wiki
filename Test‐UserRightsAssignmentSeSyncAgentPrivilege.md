# Test-UserRightsAssignmentSeSyncAgentPrivilege

## SYNOPSIS

2.2.47 Ensure 'Synchronize directory service data' is set to 'No One' (DC only)

## DESCRIPTION

This security setting determines which users and groups have the authority to synchronize all directory service data. This is also known as Active Directory synchronization.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeSyncAgentPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.47    (L1) Ensure 'Synchronize directory service data' is set to 'No One' (DC only)                       Group Policy Settings     True
```
