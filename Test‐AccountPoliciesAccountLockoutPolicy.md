# Test-AccountPoliciesAccountLockoutPolicy

## SYNOPSIS

1.2 Account Lockout Policy

## DESCRIPTION

This command will test all the settings defined in section 1.2 of the CIS Microsoft Windows Server 2022 Benchmark v2.0.0.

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
Test-AccountPoliciesAccountLockoutPolicy
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.2.1     (L1) Ensure 'Account lockout duration' is set to '15 or more minute(s)'                             Group Policy Settings     True    
1.2.2     (L1) Ensure 'Account lockout threshold' is set to '5 or fewer invalid logon attempt(s), but not 0'  Group Policy Settings     True    
1.2.3     (L1) Ensure 'Allow Administrator account lockout' is set to 'Enabled'                               Group Policy Settings     True
```
