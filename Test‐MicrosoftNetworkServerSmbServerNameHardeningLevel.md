# Test-MicrosoftNetworkServerSmbServerNameHardeningLevel

## SYNOPSIS

2.3.9.5 (L1) Ensure 'Microsoft network server: Server SPN target name validation level' is set to 'Accept if provided by client' or higher (MS only)

## DESCRIPTION

This policy setting controls the level of validation a computer with shared folders or printers (the server) performs on the service principal name (SPN) that is provided by the client computer when it establishes a session using the server message block (SMB) protocol.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-MicrosoftNetworkServerSmbServerNameHardeningLevel
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.9.5   (L1) Ensure 'Microsoft network server: Server SPN target name validation level' is set to 'Accep... Group Policy Settings     True
```
