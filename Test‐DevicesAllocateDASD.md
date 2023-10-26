# Test-DevicesAllocateDASD

## SYNOPSIS

2.3.4.1 (L1) Ensure 'Devices: Allowed to format and eject removable media' is set to 'Administrators'

## DESCRIPTION

This policy setting determines who is allowed to format and eject removable NTFS media.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DevicesAllocateDASD
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.4.1   (L1) Ensure 'Devices: Allowed to format and eject removable media' is set to 'Administrators'       Group Policy Settings     True
```
