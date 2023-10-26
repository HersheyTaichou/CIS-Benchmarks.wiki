# Test-AuditSCENoApplyLegacyAuditPolicy

## SYNOPSIS

2.3.2.1 (L1) Ensure 'Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings' is set to 'Enabled'

## DESCRIPTION

This policy setting allows administrators to enable the more precise auditing capabilities present in Windows Vista and later.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-AuditSCENoApplyLegacyAuditPolicy
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.2.1   (L1) Ensure 'Audit: Force audit policy subcategory settings (Windows Vista or later) to override... Group Policy Settings     True
```
