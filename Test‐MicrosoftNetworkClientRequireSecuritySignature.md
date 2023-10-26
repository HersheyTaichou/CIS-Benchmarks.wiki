# Test-MicrosoftNetworkClientRequireSecuritySignature

## SYNOPSIS

2.3.8.1 (L1) Ensure 'Microsoft network client: Digitally sign communications (always)' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether packet signing is required by the SMB client component.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-MicrosoftNetworkClientRequireSecuritySignature
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.8.1   (L1) Ensure 'Microsoft network client: Digitally sign communications (always)' is set to 'Enabled'  Group Policy Settings     True
```
