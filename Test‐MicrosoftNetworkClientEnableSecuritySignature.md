# Test-MicrosoftNetworkClientEnableSecuritySignature

## SYNOPSIS

2.3.8.2 (L1) Ensure 'Microsoft network client: Digitally sign communications (if server agrees)' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether the SMB client will attempt to negotiate SMB packet signing.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-MicrosoftNetworkClientEnableSecuritySignature
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.8.2   (L1) Ensure 'Microsoft network client: Digitally sign communications (if server agrees)' is set ... Group Policy Settings     True
```
