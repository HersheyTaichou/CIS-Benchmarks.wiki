# Test-DomainMemberDisablePasswordChange

## SYNOPSIS

2.3.6.4 (L1) Ensure 'Domain member: Disable machine account password changes' is set to 'Disabled'

## DESCRIPTION

This policy setting determines whether a domain member can periodically change its computer account password.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DomainMemberDisablePasswordChange
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.6.4   (L1) Ensure 'Domain member: Disable machine account password changes' is set to 'Disabled'          Group Policy Settings     True
```
