# Test-UserRightsAssignmentSeBackupPrivilege

## SYNOPSIS

2.2.10 Ensure 'Back up files and directories' is set to 'Administrators'

## DESCRIPTION

This policy setting allows users to circumvent file and directory permissions to back up the system. This user right is enabled only when an application (such as NTBACKUP) attempts to access a file or directory through the NTFS file system backup application programming interface (API). Otherwise, the assigned file and directory permissions apply.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeBackupPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.10    (L1) Ensure 'Allow log on locally' is set to 'Administrators'                                       Group Policy Settings     True
```
