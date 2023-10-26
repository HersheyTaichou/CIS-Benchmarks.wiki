# Test-UserAccountControlPromptOnSecureDesktop

## SYNOPSIS

2.3.17.7 (L1) Ensure 'User Account Control: Switch to the secure desktop when prompting for elevation' is set to 'Enabled'

## DESCRIPTION

This policy setting controls whether the elevation request prompt is displayed on the interactive user's desktop or the secure desktop.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserAccountControlPromptOnSecureDesktop
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.17.7  (L1) Ensure 'User Account Control: Switch to the secure desktop when prompting for elevation' is... Group Policy Settings     True
```
