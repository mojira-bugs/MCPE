# Minecraft Bedrock Edition issue mirror

Use this repository to reference Mojira reports from GitHub issues, pull requests, and comments. The mirror keeps each report’s description and open or closed state in GitHub.

This repository's issue numbers match Mojira reports. For example, reference [MCPE-4](https://bugs.mojang.com/browse/MCPE-4) as [`mojira-bugs/MCPE#4`](https://github.com/mojira-bugs/MCPE/issues/4) from any GitHub repository.

The [sync workflow](.github/workflows/sync-mojira.yml) runs hourly. Given the volume of Mojira reports, some may be skipped. The sync prioritizes the latest updates.

An open issue labeled `placeholder` reserves a number for a report that is unavailable in Mojira. Its open state does not indicate that a bug is active. If the report becomes available, the mirror fills in the same GitHub issue. For current status or to report a bug, use [Mojira](https://bugs.mojang.com/browse/MCPE).
