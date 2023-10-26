# Test-UserRightsAssignmentSeSecurityPrivilege

## SYNOPSIS

2.2.37 Ensure 'Manage auditing and security log' is set to 'Administrators' and (when Exchange is running in the environment) 'Exchange Servers' (DC only)
2.2.38 Ensure 'Manage auditing and security log' is set to 'Administrators' (MS only)

## DESCRIPTION

This policy setting determines which users can change the auditing options for files and directories and clear the Security log.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeSecurityPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.37    (L1) Ensure 'Manage auditing and security log' is set to 'Administrators' and (when Exchange is ... Group Policy Settings     True
```
