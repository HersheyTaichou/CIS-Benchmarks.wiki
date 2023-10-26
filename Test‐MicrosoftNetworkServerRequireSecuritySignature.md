# Test-MicrosoftNetworkServerRequireSecuritySignature

## SYNOPSIS

2.3.9.2 (L1) Ensure 'Microsoft network server: Digitally sign communications (always)' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether packet signing is required by the SMB server component.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-MicrosoftNetworkServerRequireSecuritySignature
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.9.2   (L1) Ensure 'Microsoft network server: Digitally sign communications (always)' is set to 'Enabled'  Group Policy Settings     True
```
