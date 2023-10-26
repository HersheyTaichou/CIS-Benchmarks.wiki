# Test-UserRightsAssignmentSeDenyServiceLogonRight

## SYNOPSIS

2.2.23 Ensure 'Deny log on as a service' to include 'Guests'

## DESCRIPTION

This security setting determines which service accounts are prevented from registering a process as a service. This user right supersedes the "Log on as a service" user right if an account is subject to both policies.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeDenyServiceLogonRight
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.23    (L1) Ensure 'Deny log on as a service' to include 'Guests'                                          Group Policy Settings     True
```
