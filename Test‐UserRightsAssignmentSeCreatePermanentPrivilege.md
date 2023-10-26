# Test-UserRightsAssignmentSeCreatePermanentPrivilege

## SYNOPSIS

2.2.16 Ensure 'Create permanent shared objects' is set to 'No One'

## DESCRIPTION

This user right is useful to kernel-mode components that extend the object namespace. However, components that run in kernel mode have this user right inherently. Therefore, it is typically not necessary to specifically assign this user right.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeCreatePermanentPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.16    (L1) Ensure 'Create permanent shared objects' is set to 'No One'                                    Group Policy Settings     True
```
