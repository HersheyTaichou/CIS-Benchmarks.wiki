# Test-NetworkSecurityForceLogoffWhenHourExpire

## SYNOPSIS

2.3.11.6 (L1) Ensure 'Network security: Force logoff when logon hours expire' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether to disconnect users who are connected to the local computer outside their user account's valid logon hours.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkSecurityForceLogoffWhenHourExpire
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.11.6  (L1) Ensure 'Network security: Force logoff when logon hours expire' is set to 'Enabled'            Group Policy Settings     True
```
