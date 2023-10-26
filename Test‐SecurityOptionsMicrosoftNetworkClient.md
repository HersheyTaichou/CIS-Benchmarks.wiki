# Test-SecurityOptionsMicrosoftNetworkClient

## SYNOPSIS

2.3.8 Microsoft Network Client

## DESCRIPTION

This command will test all the settings defined in section 2.3.8 of the CIS Microsoft Windows Server 2022 Benchmark v2.0.0.

## PARAMETERS

### -Level \<Int32\>

This parameter is used to filter by the benchmark level.

The valid options are:

1 = Level 1 of the benchmark. This is intended to provide a solid baseline for security.

2 = Level 2 of the benchmark. This is intended to provide a higher level of security, at the risk of breaking some functionality. This level requires and includes all the Level 1 benchmarks

|  |  |
| ----- | ----- |
| Required? | true |
| Position? | 1 |
| Default value | 0 |
| Accept pipeline input? | false |

### -NextGenerationWindowsSecurity \<Boolean\>

This parameter is used to enable the Next Generation Windows Security optional add-on to the CIS Benchmark.

These settings are recommended in environments taht can support them.

|  |  |
| ----- | ----- |
| Required? | false |
| Position? | 2 |
| Default value | False |
| Accept pipeline input? | false |

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-SecurityOptionsMicrosoftNetworkClient -Level 1
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.8.1   (L1) Ensure 'Microsoft network client: Digitally sign communications (always)' is set to 'Enabled'  Group Policy Settings     True    
2.3.8.2   (L1) Ensure 'Microsoft network client: Digitally sign communications (if server agrees)' is set ... Group Policy Settings     True    
2.3.8.3   (L1) Ensure 'Microsoft network client: Send unencrypted password to third-party SMB servers' is ... Group Policy Settings     True
```
