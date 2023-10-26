# Test-NetworkAccessNullSessionShares

## SYNOPSIS

2.3.10.12 (L1) Ensure 'Network access: Shares that can be accessed anonymously' is set to 'None'

## DESCRIPTION

This policy setting determines which network shares can be accessed by anonymous users. The default configuration for this policy setting has little effect because all users have to be authenticated before they can access shared resources on the server.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkAccessNullSessionShares
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.10.12 (L1) Ensure 'Network access: Shares that can be accessed anonymously' is set to 'None'              Group Policy Settings     True
```
