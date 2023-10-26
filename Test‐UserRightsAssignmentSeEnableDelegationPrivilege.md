# Test-UserRightsAssignmentSeEnableDelegationPrivilege

## SYNOPSIS

2.2.27 Ensure 'Enable computer and user accounts to be trusted for delegation' is set to 'Administrators' (DC only)
2.2.28 Ensure 'Enable computer and user accounts to be trusted for delegation' is set to 'No One' (MS only)

## DESCRIPTION

This policy setting allows users to change the Trusted for Delegation setting on a computer object in Active Directory. Abuse of this privilege could allow unauthorized users to impersonate other users on the network.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeEnableDelegationPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.27    (L1) Ensure 'Enable computer and user accounts to be trusted for delegation' is set to 'Administ... Group Policy Settings     True
```
