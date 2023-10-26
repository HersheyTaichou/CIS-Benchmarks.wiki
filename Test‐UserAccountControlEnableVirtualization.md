# Test-UserAccountControlEnableVirtualization

## SYNOPSIS

2.3.17.8 (L1) Ensure 'User Account Control: Virtualize file and registry write failures to per-user locations' is set to 'Enabled'

## DESCRIPTION

This policy setting controls whether application write failures are redirected to defined registry and file system locations.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserAccountControlEnableVirtualization
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.17.8  (L1) Ensure 'User Account Control: Virtualize file and registry write failures to per-user locat... Group Policy Settings     True
```
