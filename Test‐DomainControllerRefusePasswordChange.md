# Test-DomainControllerRefusePasswordChange

## SYNOPSIS

2.3.5.5 (L1) Ensure 'Domain controller: Refuse machine account password changes' is set to 'Disabled' (DC only)

## DESCRIPTION

This security setting determines whether Domain Controllers will refuse requests from member computers to change computer account passwords.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DomainControllerRefusePasswordChange
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.5.5   (L1) Ensure 'Domain controller: Refuse machine account password changes' is set to 'Disabled' (D... Group Policy Settings     True
```
