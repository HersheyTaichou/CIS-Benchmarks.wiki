# Test-SystemServicesSpooler

## SYNOPSIS

5.1 (L1) Ensure 'Print Spooler (Spooler)' is set to 'Disabled' (DC only)
5.2 (L2) Ensure 'Print Spooler (Spooler)' is set to 'Disabled' (MS only)

## DESCRIPTION

This service spools print jobs and handles interaction with printers.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-SystemServicesSpooler
```

```text
Number                Name                                                                                                Source                    Pass    
--------------------  ------------------                                                                                  ------                    ----    
5.1                   (L1) Ensure 'Print Spooler (Spooler)' is set to 'Disabled' (DC only)                                Group Policy Settings     True
```
