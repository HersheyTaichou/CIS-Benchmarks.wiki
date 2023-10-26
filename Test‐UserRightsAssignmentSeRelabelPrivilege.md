# Test-UserRightsAssignmentSeRelabelPrivilege

## SYNOPSIS

2.2.39 Ensure 'Modify an object label' is set to 'No One'

## DESCRIPTION

This privilege determines which user accounts can modify the integrity label of objects, such as files, registry keys, or processes owned by other users. Processes running under a user account can modify the label of an object owned by that user to a lower level without this privilege.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeRelabelPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.39    (L1) Ensure 'Modify an object label' is set to 'No One'                                             Group Policy Settings     True
```
