---
title: "Week 3 Worklog"
date: 2026-04-17
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---
### Week 3 Objectives:
* Deploy a shared storage system (NFS) on the Cloud using Amazon EFS.
* Test system performance using real-world benchmarking tools.

### Tasks to be implemented this week:

| Day | Tasks | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| Fri | - Explore EFS architecture:<br>&emsp; + Mount targets & Security Groups.<br>&emsp; + Performance Modes (General, Max I/O). | 01/05/2026 | 01/05/2026 | Amazon EFS documentation |
| Mon | - **EFS Practice:**<br>&emsp; + Create an Amazon EFS File System.<br>&emsp; + Configure Mount Targets for VPC Subnets. | 04/05/2026 | 04/05/2026 | Mount Targets & VPC for EFS guide |
| Tue | - **NFS Connection:**<br>&emsp; + Mount EFS to multiple EC2 instances.<br>&emsp; + Configure `/etc/fstab` for automatic mounting on boot. | 05/05/2026 | 05/05/2026 | EFS mount on EC2 / fstab guide |
| Wed | - Stress-test tools:<br>&emsp; + Explore the `dd` command to create I/O test files.<br>&emsp; + Evaluate actual read/write metrics on EFS. | 06/05/2026 | 06/05/2026 | I/O benchmark with dd command doc |
| Thu | - **Performance report:**<br>&emsp; + Perform a 1GiB read/write data test.<br>&emsp; + Log results and optimize settings. | 07/05/2026 | 07/05/2026 | EFS Performance Modes documentation |

### Week 3 Achievements:
* Successfully set up a shared EFS storage system across multiple EC2 servers.
* Understood how to configure automatic NFS mounts on Linux.
* Mastered storage performance testing (benchmarking) techniques using the `dd` tool.