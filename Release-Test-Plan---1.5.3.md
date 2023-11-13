> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.5.3)

> Contributor is testing: Chris, Yang, Roger, Nitendra, Khushboo

# Testing Version: v1.5.3-rc1

## e2e Pipelines

✅❌ - Analyze test result of SLES on 1.5.x (AMD) - Roger

✅❌ - Analyze test result of SLES on 1.5.x (ARM) - Roger

✅❌ - Analyze upgrade test result of SLES on 1.5.x (AMD) - Chris

✅❌ - Analyze upgrade test result of SLES on 1.5.x (ARM) - Chris

## Non-e2e Pipelines

~✅❌ - Benchmark (compare with 1.4.4) - Chris~

~✅❌ - Air-Gap (manifest, helm chart) - Chris~

✅❌ - Vulnerability scanning - Yang

~✅❌ - Negative Testing - Yang~

## Manual Tests

TBU

## Chart Testing

✅❌ - v2.7.x Rancher - Khushboo, Roger

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.4
       4. Upgrade from v1.5.2

✅❌ - v2.8.x Rancher - Khushboo, Roger

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.4
       4. Upgrade from v1.5.2

✅❌ - Longhorn Chart - Chris

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.4
       4. Upgrade from v1.5.2
