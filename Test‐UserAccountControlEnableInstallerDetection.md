# Test-UserAccountControlEnableInstallerDetection

## SYNOPSIS

2.3.17.4 (L1) Ensure 'User Account Control: Detect application installations and prompt for elevation' is set to 'Enabled'

## DESCRIPTION

This policy setting controls the behavior of application installation detection for the computer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserAccountControlEnableInstallerDetection
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.17.4  (L1) Ensure 'User Account Control: Detect application installations and prompt for elevation' is... Group Policy Settings     True
```
