# Test-AccountsNoConnectedUser

## SYNOPSIS

2.3.1.1 (L1) Ensure 'Accounts: Block Microsoft accounts' is set to 'Users can't add or log on with Microsoft accounts'

## DESCRIPTION

This policy setting prevents users from adding new Microsoft accounts on this computer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-AccountsNoConnectedUser
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.1.1   (L1) Ensure 'Accounts: Block Microsoft accounts' is set to 'Users can't add or log on with Micro... Group Policy Settings     True
```
