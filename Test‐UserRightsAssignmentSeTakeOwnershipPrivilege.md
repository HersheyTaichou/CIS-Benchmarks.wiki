# Test-UserRightsAssignmentSeTakeOwnershipPrivilege

## SYNOPSIS

2.2.48 Ensure 'Take ownership of files or other objects' is set to 'Administrators'

## DESCRIPTION

This policy setting allows users to take ownership of files, folders, registry keys, processes, or threads. This user right bypasses any permissions that are in place to protect objects to give ownership to the specified user.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeTakeOwnershipPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.48    (L1) Ensure 'Take ownership of files or other objects' is set to 'Administrators'                   Group Policy Settings     True
```
