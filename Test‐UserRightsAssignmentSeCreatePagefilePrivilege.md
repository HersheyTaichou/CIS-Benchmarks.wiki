# Test-UserRightsAssignmentSeCreatePagefilePrivilege

## SYNOPSIS

2.2.13 Ensure 'Create a pagefile' is set to 'Administrators'

## DESCRIPTION

This policy setting allows users to change the size of the pagefile. By making the pagefile extremely large or extremely small, an attacker could easily affect the performance of a compromised computer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeCreatePagefilePrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.13    (L1) Ensure 'Create a pagefile' is set to 'Administrators'                                          Group Policy Settings     True
```
