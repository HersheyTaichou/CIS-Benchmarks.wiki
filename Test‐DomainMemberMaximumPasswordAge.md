# Test-DomainMemberMaximumPasswordAge

## SYNOPSIS

2.3.6.5 (L1) Ensure 'Domain member: Maximum machine account password age' is set to '30 or fewer days, but not 0'

## DESCRIPTION

This policy setting determines the maximum allowable age for a computer account password.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DomainMemberMaximumPasswordAge
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.6.5   (L1) Ensure 'Domain member: Maximum machine account password age' is set to '30 or fewer days, b... Group Policy Settings     True
```
