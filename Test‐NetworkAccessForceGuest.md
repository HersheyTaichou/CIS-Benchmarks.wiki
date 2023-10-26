# Test-NetworkAccessForceGuest

## SYNOPSIS

2.3.10.13 (L1) Ensure 'Network access: Sharing and security model for local accounts' is set to 'Classic - local users authenticate as themselves'

## DESCRIPTION

This policy setting determines how network logons that use local accounts are authenticated.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkAccessForceGuest
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.10.13 (L1) Ensure 'Network access: Sharing and security model for local accounts' is set to 'Classic -... Group Policy Settings     True
```
