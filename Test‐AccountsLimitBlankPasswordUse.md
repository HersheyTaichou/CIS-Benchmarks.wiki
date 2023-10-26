# Test-AccountsLimitBlankPasswordUse

## SYNOPSIS

2.3.1.3 (L1) Ensure 'Accounts: Limit local account use of blank passwords to console logon only' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether local accounts that are not password protected can be used to log on from locations other than the physical computer console.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-AccountsLimitBlankPasswordUse
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.1.3   (L1) Ensure 'Accounts: Limit local account use of blank passwords to console logon only' is set ... Group Policy Settings     True
```
