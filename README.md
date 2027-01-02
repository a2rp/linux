# Linux Notes

![linux notes overview](screenshot.png)

A beginner-friendly, chapter-based Linux course scaffold. It is designed to grow from first terminal commands into practical system administration, Bash scripting, networking, security, troubleshooting, and guided projects.

## Who this course is for

These notes are for learners who are new to Linux or want a structured command-line and administration reference. No Linux experience is required. Basic computer use is enough to begin. Familiarity with programming or networking is useful later, but the early lessons introduce the needed ideas.

## Safe ways to practice

Use a virtual machine, a disposable cloud instance, or Windows Subsystem for Linux for practice. Keep important files backed up. Read commands before running them, especially commands using sudo, recursive deletion, disk formatting, permissions, or firewall changes. Never run destructive examples on a system containing data you need.

Command examples may differ among distributions. The course will identify when a command is specific to Debian/Ubuntu, Fedora/RHEL, Arch, or another family. Check your distribution documentation before changing system services or packages.

## How to study

1. Follow the numbered lessons in order.
2. Type each command yourself and observe its output.
3. Practice in a safe Linux environment rather than on a production machine.
4. Complete the exercises before checking their answers.
5. Change one thing at a time when troubleshooting.
6. Keep a small lab journal with commands, errors, and what fixed them.

## Course contents

The course contains 61 completed lessons, progressing from Linux fundamentals and command-line skills through system administration, security, troubleshooting, and two guided capstone projects. Lessons include beginner-friendly explanations, command examples, practice exercises, challenges, and answer keys. Distribution-specific behavior is noted where relevant; always check the official documentation for your installed release before changing a system.
- [Linux Basics What Linux Is And Where It Is Used](lessons/001-linux-basics-what-linux-is-and-where-it-is-used.md)
- [Choosing A Linux Distribution And Understanding Releases](lessons/002-choosing-a-linux-distribution-and-understanding-releases.md)
- [Installing Linux In A Virtual Machine Or Wsl](lessons/003-installing-linux-in-a-virtual-machine-or-wsl.md)
- [First Login Desktop Terminal And Shell](lessons/004-first-login-desktop-terminal-and-shell.md)
- [Terminal Basics Prompts Commands And Options](lessons/005-terminal-basics-prompts-commands-and-options.md)
- [Getting Help With Man Pages Info And Help](lessons/006-getting-help-with-man-pages-info-and-help.md)
- [Filesystem Hierarchy And Important Directories](lessons/007-filesystem-hierarchy-and-important-directories.md)
- [Absolute Relative Paths And Navigation](lessons/008-absolute-relative-paths-and-navigation.md)
- [Creating Copying Moving And Removing Files](lessons/009-creating-copying-moving-and-removing-files.md)
- [Reading Files With Cat Less Head And Tail](lessons/010-reading-files-with-cat-less-head-and-tail.md)
- [Editing Text With Nano And Vim](lessons/011-editing-text-with-nano-and-vim.md)
- [File Types Extensions And Archives](lessons/012-file-types-extensions-and-archives.md)
- [Wildcards Globbing And Quoting](lessons/013-wildcards-globbing-and-quoting.md)
- [Environment Variables Path And Shell Startup](lessons/014-environment-variables-path-and-shell-startup.md)
- [Bash Variables Input And Output](lessons/015-bash-variables-input-and-output.md)
- [Bash Conditionals Loops And Functions](lessons/016-bash-conditionals-loops-and-functions.md)
- [Pipes Redirection And Command Chaining](lessons/017-pipes-redirection-and-command-chaining.md)
- [Searching Text With Grep And Regular Expressions](lessons/018-searching-text-with-grep-and-regular-expressions.md)
- [Text Processing With Cut Sort Uniq Wc And Tr](lessons/019-text-processing-with-cut-sort-uniq-wc-and-tr.md)
- [Sed Awk And Practical Text Transforms](lessons/020-sed-awk-and-practical-text-transforms.md)
- [Finding Files With Find And Locate](lessons/021-finding-files-with-find-and-locate.md)
- [Users Groups And Account Management](lessons/022-users-groups-and-account-management.md)
- [File Permissions Ownership And Umask](lessons/023-file-permissions-ownership-and-umask.md)
- [Special Permissions Acls And Sudo](lessons/024-special-permissions-acls-and-sudo.md)
- [Processes Jobs Signals And Resource Monitoring](lessons/025-processes-jobs-signals-and-resource-monitoring.md)
- [Systemd Services And Service Management](lessons/026-systemd-services-and-service-management.md)
- [System Logs Journalctl And Log Rotation](lessons/027-system-logs-journalctl-and-log-rotation.md)
- [Software Packages Apt Dnf And Package Repositories](lessons/028-software-packages-apt-dnf-and-package-repositories.md)
- [Kernel Modules And Hardware Information](lessons/029-kernel-modules-and-hardware-information.md)
- [Disks Partitions Filesystems And Mounts](lessons/030-disks-partitions-filesystems-and-mounts.md)
- [Storage Usage Inodes And Filesystem Health](lessons/031-storage-usage-inodes-and-filesystem-health.md)
- [Networking Ip Addresses Routes And Dns](lessons/032-networking-ip-addresses-routes-and-dns.md)
- [Network Tools Curl Ss Ping And Troubleshooting](lessons/033-network-tools-curl-ss-ping-and-troubleshooting.md)
- [Ssh Keys Secure Remote Login And Scp](lessons/034-ssh-keys-secure-remote-login-and-scp.md)
- [Firewalls Ports And Host Security](lessons/035-firewalls-ports-and-host-security.md)
- [Bash Scripting Structure Arguments And Exit Codes](lessons/036-bash-scripting-structure-arguments-and-exit-codes.md)
- [Safe Scripts Validation Error Handling And Debugging](lessons/037-safe-scripts-validation-error-handling-and-debugging.md)
- [Cron And Systemd Timers For Scheduled Work](lessons/038-cron-and-systemd-timers-for-scheduled-work.md)
- [Backup Strategies Archives And Restore Practice](lessons/039-backup-strategies-archives-and-restore-practice.md)
- [Security Updates Secrets And Least Privilege](lessons/040-security-updates-secrets-and-least-privilege.md)
- [Troubleshooting Boot Disk Memory And Network Issues](lessons/041-troubleshooting-boot-disk-memory-and-network-issues.md)
- [Boot Process Grub And Recovery Mode](lessons/042-boot-process-grub-and-recovery-mode.md)
- [Git Basics For Linux Command Line Workflows](lessons/043-git-basics-for-linux-command-line-workflows.md)
- [Containers And Linux Namespaces Introduction](lessons/044-containers-and-linux-namespaces-introduction.md)
- [Virtualization And Resource Isolation](lessons/045-virtualization-and-resource-isolation.md)
- [Desktop Linux Users Graphics And Accessibility](lessons/046-desktop-linux-users-graphics-and-accessibility.md)
- [Remote Linux Administration And Automation](lessons/047-remote-linux-administration-and-automation.md)
- [Performance Monitoring Cpu Memory Disk And Network](lessons/048-performance-monitoring-cpu-memory-disk-and-network.md)
- [System Maintenance Cleanup And Capacity Planning](lessons/049-system-maintenance-cleanup-and-capacity-planning.md)
- [Privacy Permissions And Safe Downloads](lessons/050-privacy-permissions-and-safe-downloads.md)
- [Working With Json And Yaml From The Terminal](lessons/051-working-with-json-and-yaml-from-the-terminal.md)
- [Process Substitution Xargs And Advanced Pipelines](lessons/052-process-substitution-xargs-and-advanced-pipelines.md)
- [Shell Customization Aliases Functions And Prompt](lessons/053-shell-customization-aliases-functions-and-prompt.md)
- [Locale Time Zones And Date Time Tools](lessons/054-locale-time-zones-and-date-time-tools.md)
- [Printing Devices And Common Desktop Tasks](lessons/055-printing-devices-and-common-desktop-tasks.md)
- [Web Server And Service Hosting Fundamentals](lessons/056-web-server-and-service-hosting-fundamentals.md)
- [Database Client And Service Management Basics](lessons/057-database-client-and-service-management-basics.md)
- [System Hardening And Security Audit Checklist](lessons/058-system-hardening-and-security-audit-checklist.md)
- [Capstone Build A Secure Linux Web Server](lessons/059-capstone-build-a-secure-linux-web-server.md)
- [Capstone Automate Backups And Health Checks](lessons/060-capstone-automate-backups-and-health-checks.md)
- [Glossary Review Exercises Answers And Admin Checklist](lessons/061-glossary-review-exercises-answers-and-admin-checklist.md)

## Suggested learning milestones

- Lessons 001–020: understand the system, navigate files, use the shell, and process text.
- Lessons 021–030: manage users, permissions, processes, services, packages, and storage.
- Lessons 031–040: troubleshoot networking, use SSH, write scripts, schedule work, and make backups.
- Lessons 041–050: maintain and secure a system, understand boot, use Git, and monitor performance.
- Lessons 051–061: practice advanced command-line workflows and complete administration projects.

## Official references

- [Linux kernel documentation](https://docs.kernel.org/)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Ubuntu documentation](https://help.ubuntu.com/)
- [Debian documentation](https://www.debian.org/doc/)

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
