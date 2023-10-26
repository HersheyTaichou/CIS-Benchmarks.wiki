# Test-UserRightsAssignmentSeDenyInteractiveLogonRight

## SYNOPSIS

2.2.24 Ensure 'Deny log on locally' to include 'Guests'

## DESCRIPTION

This security setting determines which users are prevented from logging on at the computer. This policy setting supersedes the "Allow log on locally" policy setting if an account is subject to both policies.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeDenyInteractiveLogonRight
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.24    (L1) Ensure 'Deny log on locally' to include 'Guests'                                               Group Policy Settings     True
```
