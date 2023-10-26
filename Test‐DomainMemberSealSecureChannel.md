# Test-DomainMemberSealSecureChannel

## SYNOPSIS

2.3.6.2 (L1) Ensure 'Domain member: Digitally encrypt secure channel data (when possible)' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether a domain member should attempt to negotiate encryption for all secure channel traffic that it initiates.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DomainMemberSealSecureChannel
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.6.2   (L1) Ensure 'Domain member: Digitally encrypt secure channel data (when possible)' is set to 'En... Group Policy Settings     True
```
