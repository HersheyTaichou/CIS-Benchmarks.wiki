# Test-DomainControllerLDAPServerIntegrity

## SYNOPSIS

2.3.5.4 (L1) Ensure 'Domain controller: LDAP server signing requirements' is set to 'Require signing' (DC only)

## DESCRIPTION

This policy setting determines whether the Lightweight Directory Access Protocol (LDAP) server requires LDAP clients to negotiate data signing.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DomainControllerLDAPServerIntegrity
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.5.4   (L1) Ensure 'Domain controller: LDAP server signing requirements' is set to 'Require signing' (D... Group Policy Settings     True
```
