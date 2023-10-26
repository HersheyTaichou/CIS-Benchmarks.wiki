# Test-DevicesAddPrinterDrivers

## SYNOPSIS

2.3.4.2 (L1) Ensure 'Devices: Prevent users from installing printer drivers' is set to 'Enabled'

## DESCRIPTION

For a computer to print to a shared printer, the driver for that shared printer must be installed on the local computer. This security setting determines who is allowed to install a printer driver as part of connecting to a shared printer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-DevicesAddPrinterDrivers
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.4.2   (L1) Ensure 'Devices: Prevent users from installing printer drivers' is set to 'Enabled'            Group Policy Settings     True
```
