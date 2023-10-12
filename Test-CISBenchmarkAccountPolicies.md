# 1 Account Policies

CISBenchmarkAudit\1AccountPolicies\1AccountPolicies.ps1

## DESCRIPTION

This command will test for all the settings defined in section 1 of the CIS Microsoft Windows Server 2022 Benchmark v2.0.0.

## PARAMETER Level

This parameter is used to filter by the benchmark level.

The valid options are:

1 = Level 1 of the benchmark. This is intended to provide a solid baseline for security.

2 = Level 2 of the benchmark. This is intended to provide a higher level of security, at the risk of breaking some functionality. This level requires and includes all the Level 1 benchmarks

## PARAMETER NextGenerationWindowsSecurity

This parameter is used to enable the Next Generation Windows Security optional add-on to the CIS Benchmark.

These settings are recommended in environments taht can support them.

## EXAMPLE

```PowerShell
Test-CISBenchmarkAccountPolicies -Level 1
```

```Text
RecommendationNumber  RecommendationName                                                   Source                    Result
--------------------  ------------------                                                   ------                    ------
1.1.1                 Ensure 'Enforce password history' is set to '24 or more password(s)' Group Policy Settings     True
1.1.1                 Ensure 'Enforce password history' is set to '24 or more password(s)' Test Fine Grained Pass... True
```
