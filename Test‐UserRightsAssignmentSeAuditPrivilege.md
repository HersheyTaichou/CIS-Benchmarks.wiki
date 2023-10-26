# Test-UserRightsAssignmentSeAuditPrivilege

## SYNOPSIS

2.2.30 Ensure 'Generate security audits' is set to 'LOCAL SERVICE, NETWORK SERVICE'

## DESCRIPTION

This policy setting determines which users or processes can generate audit records in the Security log.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeAuditPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.30    (L1) Ensure 'Generate security audits' is set to 'LOCAL SERVICE, NETWORK SERVICE'                   Group Policy Settings     True
```
