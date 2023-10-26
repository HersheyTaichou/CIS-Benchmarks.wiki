# Test-UserRightsAssignmentSeDebugPrivilege

## SYNOPSIS

2.2.19 Ensure 'Debug programs' is set to 'Administrators'

## DESCRIPTION

This policy setting determines which user accounts will have the right to attach a debugger to any process or to the kernel, which provides complete access to sensitive and critical operating system components. Developers who are debugging their own applications do not need to be assigned this user right; however, developers who are debugging new system components will need it.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeDebugPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.19    (L1) Ensure 'Debug programs' is set to 'Administrators'                                             Group Policy Settings     True
```
