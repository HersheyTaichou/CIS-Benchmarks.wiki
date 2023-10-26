# Test-NetworkSecurityLDAPClientIntegrity

## SYNOPSIS

2.3.11.8 (L1) Ensure 'Network security: LDAP client signing requirements' is set to 'Negotiate signing' or higher

## DESCRIPTION

This policy setting determines the level of data signing that is requested on behalf of clients that issue LDAP BIND requests.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkSecurityLDAPClientIntegrity
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.11.8  (L1) Ensure 'Network security: LDAP client signing requirements' is set to 'Negotiate signing' o... Group Policy Settings     True
```
