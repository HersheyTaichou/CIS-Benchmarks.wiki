# Test-NetworkAccessAllowedExactPaths

## SYNOPSIS

2.3.10.8 (L1) Configure 'Network access: Remotely accessible registry paths' is configured

## DESCRIPTION

This policy setting determines which registry paths will be accessible over the network, regardless of the users or groups listed in the access control list (ACL) of the winreg registry key.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkAccessAllowedExactPaths
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.10.8  (L1) Configure 'Network access: Remotely accessible registry paths' is configured                   Group Policy Settings     True
```
