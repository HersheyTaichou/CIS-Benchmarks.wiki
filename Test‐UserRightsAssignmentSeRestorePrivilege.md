# Test-UserRightsAssignmentSeRestorePrivilege

## SYNOPSIS

2.2.45 Ensure 'Restore files and directories' is set to 'Administrators'

## DESCRIPTION

This policy setting determines which users can bypass file, directory, registry, and other persistent object permissions when restoring backed up files and directories on computers that run Windows Vista (or newer) in your environment. This user right also determines which users can set valid security principals as object owners; it is similar to the Back up files and directories user right.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeRestorePrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.45    (L1) Ensure 'Restore files and directories' is set to 'Administrators'                              Group Policy Settings     True
```
