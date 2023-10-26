# Test-UserRightsAssignmentSeInteractiveLogonRight

## SYNOPSIS

2.2.7 Ensure 'Allow log on locally' is set to 'Administrators'

## DESCRIPTION

This policy setting determines which users can interactively log on to computers in your environment. Logons that are initiated by pressing the CTRL+ALT+DEL key sequence on the client computer keyboard require this user right. Users who attempt to log on through Terminal Services / Remote Desktop Services or IIS also require this user right.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeInteractiveLogonRight
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.7     (L1) Ensure 'Allow log on locally' is set to 'Administrators'                                       Group Policy Settings     True
```
