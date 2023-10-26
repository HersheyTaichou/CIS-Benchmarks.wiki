# Test-UserRightsAssignmentSeMachineAccountPrivilege

## SYNOPSIS

2.2.5 Ensure 'Add workstations to domain' is set to 'Administrators' (DC only)

## DESCRIPTION

This policy setting specifies which users can add computer workstations to the domain. For this policy setting to take effect, it must be assigned to the user as part of the Default Domain Controller Policy for the domain. A user who has been assigned this right can add up to 10 workstations to the domain. Users who have been assigned the Create Computer Objects permission for an OU or the Computers container in Active Directory can add an unlimited number of computers to the domain, regardless of whether or not they have been assigned the Add workstations to domain user right.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeMachineAccountPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.5     (L1) Ensure 'Add workstations to domain' is set to 'Administrators' (DC only)                       Group Policy Settings     True
```
