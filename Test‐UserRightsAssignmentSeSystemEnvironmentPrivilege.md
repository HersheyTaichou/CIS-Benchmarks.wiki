# Test-UserRightsAssignmentSeSystemEnvironmentPrivilege

## SYNOPSIS

2.2.40 Ensure 'Modify firmware environment values' is set to 'Administrators'

## DESCRIPTION

This policy setting allows users to configure the system-wide environment variables that affect hardware configuration. This information is typically stored in the Last Known Good Configuration. Modification of these values and could lead to a hardware failure that would result in a denial of service condition.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeSystemEnvironmentPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.40    (L1) Ensure 'Modify firmware environment values' is set to 'Administrators'                         Group Policy Settings     True
```
