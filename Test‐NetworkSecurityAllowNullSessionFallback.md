# Test-NetworkSecurityAllowNullSessionFallback

## SYNOPSIS

2.3.11.2 (L1) Ensure 'Network security: Allow LocalSystem NULL session fallback' is set to 'Disabled'

## DESCRIPTION

This policy setting determines whether NTLM is allowed to fall back to a NULL session when used with LocalSystem.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkSecurityAllowNullSessionFallback
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.11.2  (L1) Ensure 'Network security: Allow LocalSystem NULL session fallback' is set to 'Disabled'        Group Policy Settings     True
```
