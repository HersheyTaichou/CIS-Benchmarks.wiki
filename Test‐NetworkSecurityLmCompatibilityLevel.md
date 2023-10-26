# Test-NetworkSecurityLmCompatibilityLevel

## SYNOPSIS

2.3.11.7 (L1) Ensure 'Network security: LAN Manager authentication level' is set to 'Send NTLMv2 response only. Refuse LM & NTLM'

## DESCRIPTION

The Network security: LAN Manager authentication level setting determines which challenge/response authentication protocol is used for network logons. This choice affects the level of authentication protocol used by clients, the level of session security negotiated, and the level of authentication accepted by servers.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkSecurityLmCompatibilityLevel
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.11.7  (L1) Ensure 'Network security: LAN Manager authentication level' is set to 'Send NTLMv2 response... Group Policy Settings     True
```
