# Test-UserAccountControlEnableLUA

## SYNOPSIS

2.3.17.6 (L1) Ensure 'User Account Control: Run all administrators in Admin Approval Mode' is set to 'Enabled'

## DESCRIPTION

This policy setting controls the behavior of all User Account Control (UAC) policy settings for the computer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserAccountControlEnableLUA
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.17.6  (L1) Ensure 'User Account Control: Run all administrators in Admin Approval Mode' is set to 'Ena... Group Policy Settings     True
```
