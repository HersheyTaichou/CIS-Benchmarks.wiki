# Test-UserAccountControlEnableSecureUIAPaths

## SYNOPSIS

2.3.17.5 (L1) Ensure 'User Account Control: Only elevate UIAccess applications that are installed in secure locations' is set to 'Enabled'

## DESCRIPTION

This policy setting controls whether applications that request to run with a User Interface Accessibility (UIAccess) integrity level must reside in a secure location in the file system.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserAccountControlEnableSecureUIAPaths
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.17.5  (L1) Ensure 'User Account Control: Only elevate UIAccess applications that are installed in secu... Group Policy Settings     True
```
