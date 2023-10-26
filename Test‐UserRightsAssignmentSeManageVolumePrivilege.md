# Test-UserRightsAssignmentSeManageVolumePrivilege

## SYNOPSIS

2.2.41 Ensure 'Perform volume maintenance tasks' is set to 'Administrators'

## DESCRIPTION

This policy setting allows users to manage the system's volume or disk configuration, which could allow a user to delete a volume and cause data loss as well as a denial-of-service condition.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeManageVolumePrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.41    (L1) Ensure 'Perform volume maintenance tasks' is set to 'Administrators'                           Group Policy Settings     True
```
