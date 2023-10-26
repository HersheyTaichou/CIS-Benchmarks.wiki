# Test-NetworkAccessRestrictAnonymousSAM

## SYNOPSIS

2.3.10.2 (L1) Ensure 'Network access: Do not allow anonymous enumeration of SAM accounts' is set to 'Enabled' (MS only)

## DESCRIPTION

This policy setting controls the ability of anonymous users to enumerate the accounts in the Security Accounts Manager (SAM).

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkAccessRestrictAnonymousSAM
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.10.2  (L1) Ensure 'Network access: Do not allow anonymous enumeration of SAM accounts' is set to 'Enab... Group Policy Settings     True
```
