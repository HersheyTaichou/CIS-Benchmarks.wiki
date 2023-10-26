# Test-NetworkAccessDisableDomainCreds

## SYNOPSIS

2.3.10.4 (L2) Ensure 'Network access: Do not allow storage of passwords and credentials for network authentication' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether Credential Manager (formerly called Stored User Names and Passwords) saves passwords or credentials for later use when it gains domain authentication.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkAccessDisableDomainCreds
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.10.4  (L2) Ensure 'Network access: Do not allow storage of passwords and credentials for network authe... Group Policy Settings     True
```
