# Test-NetworkSecurityNTLMMinClientSec

## SYNOPSIS

2.3.11.9 (L1) Ensure 'Network security: Minimum session security for NTLM SSP based (including secure RPC) clients' is set to 'Require NTLMv2 session security, Require 128-bit encryption'

## DESCRIPTION

This policy setting determines which behaviors are allowed by clients for applications using the NTLM Security Support Provider (SSP).

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkSecurityNTLMMinClientSec
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.11.9  (L1) Ensure 'Network security: Minimum session security for NTLM SSP based (including secure RPC... Group Policy Settings     True
```
