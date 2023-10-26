# Test-InteractiveLogonForceUnlockLogon

## SYNOPSIS

2.3.7.8 (L1) Ensure 'Interactive logon: Require Domain Controller Authentication to unlock workstation' is set to 'Enabled' (MS Only)

## DESCRIPTION

Logon information is required to unlock a locked computer. For domain accounts, this security setting determines whether it is necessary to contact a Domain Controller to unlock a computer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-InteractiveLogonForceUnlockLogon
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.7.8   (L1) Ensure 'Interactive logon: Require Domain Controller Authentication to unlock workstation' ... Group Policy Settings     True
```
