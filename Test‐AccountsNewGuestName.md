# Test-AccountsNewGuestName

## SYNOPSIS

2.3.1.5 (L1) Configure 'Accounts: Rename guest account'

## DESCRIPTION

The built-in local guest account is another well-known name to attackers. It is recommended to rename this account to something that does not indicate its purpose. Even if you disable this account, which is recommended, ensure that you rename it for added security.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-AccountsNewGuestName
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.1.5   (L1) Configure 'Accounts: Rename guest account'                                                     Group Policy Settings     True
```
