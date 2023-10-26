# Test-InteractiveLogonCachedLogonsCount

## SYNOPSIS

2.3.7.6 (L2) Ensure 'Interactive logon: Number of previous logons to cache (in case domain controller is not available)' is set to '4 or fewer logon(s)' (MS only)

## DESCRIPTION

This policy setting determines whether a user can log on to a Windows domain using cached account information.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-InteractiveLogonCachedLogonsCount
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.7.6   (L2) Ensure 'Interactive logon: Number of previous logons to cache (in case domain controller is... Group Policy Settings     True
```
