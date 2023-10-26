# Test-DomainMemberRequireStrongKey

## SYNOPSIS

2.3.6.6 (L1) Ensure 'Domain member: Require strong (Windows 2000 or later) session key' is set to 'Enabled'

## DESCRIPTION

When this policy setting is enabled, a secure channel can only be established with Domain Controllers that are capable of encrypting secure channel data with a strong (128-bit) session key.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DomainMemberRequireStrongKey
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.6.6   (L1) Ensure 'Domain member: Require strong (Windows 2000 or later) session key' is set to 'Enabled' Group Policy Settings     True
```
