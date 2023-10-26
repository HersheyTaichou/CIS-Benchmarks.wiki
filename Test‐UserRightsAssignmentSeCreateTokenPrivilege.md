# Test-UserRightsAssignmentSeCreateTokenPrivilege

## SYNOPSIS

2.2.14 Ensure 'Create a token object' is set to 'No One'

## DESCRIPTION

This policy setting allows a process to create an access token, which may provide elevated rights to access sensitive data.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeCreateTokenPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.14    (L1) Ensure 'Create a token object' is set to 'No One'                                              Group Policy Settings     True
```
