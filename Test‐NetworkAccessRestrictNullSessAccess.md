# Test-NetworkAccessRestrictNullSessAccess

## SYNOPSIS

2.3.10.10 (L1) Ensure 'Network access: Restrict anonymous access to Named Pipes and Shares' is set to 'Enabled'

## DESCRIPTION

When enabled, this policy setting restricts anonymous access to only those shares and pipes that are named in the "Network access: Named pipes that can be accessed anonymously" and "Network access: Shares that can be accessed anonymously" settings.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkAccessRestrictNullSessAccess
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.10.10 (L1) Ensure 'Network access: Restrict anonymous access to Named Pipes and Shares' is set to 'Ena... Group Policy Settings     True
```
