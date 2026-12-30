# Linux Notes

A beginner-friendly, chapter-based Linux course scaffold. It is designed to grow from first terminal commands into practical system administration, Bash scripting, networking, security, troubleshooting, and guided projects.

## Who this course is for

These notes are for learners who are new to Linux or want a structured command-line and administration reference. No Linux experience is required. Basic computer use is enough to begin. Familiarity with programming or networking is useful later, but the early chapters introduce the needed ideas.

## Safe ways to practice

Use a virtual machine, a disposable cloud instance, or Windows Subsystem for Linux for practice. Keep important files backed up. Read commands before running them, especially commands using sudo, recursive deletion, disk formatting, permissions, or firewall changes. Never run destructive examples on a system containing data you need.

Command examples may differ among distributions. The course will identify when a command is specific to Debian/Ubuntu, Fedora/RHEL, Arch, or another family. Check your distribution documentation before changing system services or packages.

## How to study

1. Follow the numbered chapters in order.
2. Type each command yourself and observe its output.
3. Practice in a safe Linux environment rather than on a production machine.
4. Complete the exercises before checking their answers.
5. Change one thing at a time when troubleshooting.
6. Keep a small lab journal with commands, errors, and what fixed them.

## Course contents

The course contains 61 completed chapters, progressing from Linux fundamentals and command-line skills through system administration, security, troubleshooting, and two guided capstone projects. Chapters include beginner-friendly explanations, command examples, practice exercises, challenges, and answer keys. Distribution-specific behavior is noted where relevant; always check the official documentation for your installed release before changing a system.
- [Linux Basics What Linux Is And Where It Is Used](notes/001-linux-basics-what-linux-is-and-where-it-is-used.md)
- [Choosing A Linux Distribution And Understanding Releases](notes/002-choosing-a-linux-distribution-and-understanding-releases.md)
- [Installing Linux In A Virtual Machine Or Wsl](notes/003-installing-linux-in-a-virtual-machine-or-wsl.md)
- [First Login Desktop Terminal And Shell](notes/004-first-login-desktop-terminal-and-shell.md)
- [Terminal Basics Prompts Commands And Options](notes/005-terminal-basics-prompts-commands-and-options.md)
- [Getting Help With Man Pages Info And Help](notes/006-getting-help-with-man-pages-info-and-help.md)
- [Filesystem Hierarchy And Important Directories](notes/007-filesystem-hierarchy-and-important-directories.md)
- [Absolute Relative Paths And Navigation](notes/008-absolute-relative-paths-and-navigation.md)
- [Creating Copying Moving And Removing Files](notes/009-creating-copying-moving-and-removing-files.md)
- [Reading Files With Cat Less Head And Tail](notes/010-reading-files-with-cat-less-head-and-tail.md)
- [Editing Text With Nano And Vim](notes/011-editing-text-with-nano-and-vim.md)
- [File Types Extensions And Archives](notes/012-file-types-extensions-and-archives.md)
- [Wildcards Globbing And Quoting](notes/013-wildcards-globbing-and-quoting.md)
- [Environment Variables Path And Shell Startup](notes/014-environment-variables-path-and-shell-startup.md)
- [Bash Variables Input And Output](notes/015-bash-variables-input-and-output.md)
- [Bash Conditionals Loops And Functions](notes/016-bash-conditionals-loops-and-functions.md)
- [Pipes Redirection And Command Chaining](notes/017-pipes-redirection-and-command-chaining.md)
- [Searching Text With Grep And Regular Expressions](notes/018-searching-text-with-grep-and-regular-expressions.md)
- [Text Processing With Cut Sort Uniq Wc And Tr](notes/019-text-processing-with-cut-sort-uniq-wc-and-tr.md)
- [Sed Awk And Practical Text Transforms](notes/020-sed-awk-and-practical-text-transforms.md)
- [Finding Files With Find And Locate](notes/021-finding-files-with-find-and-locate.md)
- [Users Groups And Account Management](notes/022-users-groups-and-account-management.md)
- [File Permissions Ownership And Umask](notes/023-file-permissions-ownership-and-umask.md)
- [Special Permissions Acls And Sudo](notes/024-special-permissions-acls-and-sudo.md)
- [Processes Jobs Signals And Resource Monitoring](notes/025-processes-jobs-signals-and-resource-monitoring.md)
- [Systemd Services And Service Management](notes/026-systemd-services-and-service-management.md)
- [System Logs Journalctl And Log Rotation](notes/027-system-logs-journalctl-and-log-rotation.md)
- [Software Packages Apt Dnf And Package Repositories](notes/028-software-packages-apt-dnf-and-package-repositories.md)
- [Kernel Modules And Hardware Information](notes/029-kernel-modules-and-hardware-information.md)
- [Disks Partitions Filesystems And Mounts](notes/030-disks-partitions-filesystems-and-mounts.md)
- [Storage Usage Inodes And Filesystem Health](notes/031-storage-usage-inodes-and-filesystem-health.md)
- [Networking Ip Addresses Routes And Dns](notes/032-networking-ip-addresses-routes-and-dns.md)
- [Network Tools Curl Ss Ping And Troubleshooting](notes/033-network-tools-curl-ss-ping-and-troubleshooting.md)
- [Ssh Keys Secure Remote Login And Scp](notes/034-ssh-keys-secure-remote-login-and-scp.md)
- [Firewalls Ports And Host Security](notes/035-firewalls-ports-and-host-security.md)
- [Bash Scripting Structure Arguments And Exit Codes](notes/036-bash-scripting-structure-arguments-and-exit-codes.md)
- [Safe Scripts Validation Error Handling And Debugging](notes/037-safe-scripts-validation-error-handling-and-debugging.md)
- [Cron And Systemd Timers For Scheduled Work](notes/038-cron-and-systemd-timers-for-scheduled-work.md)
- [Backup Strategies Archives And Restore Practice](notes/039-backup-strategies-archives-and-restore-practice.md)
- [Security Updates Secrets And Least Privilege](notes/040-security-updates-secrets-and-least-privilege.md)
- [Troubleshooting Boot Disk Memory And Network Issues](notes/041-troubleshooting-boot-disk-memory-and-network-issues.md)
- [Boot Process Grub And Recovery Mode](notes/042-boot-process-grub-and-recovery-mode.md)
- [Git Basics For Linux Command Line Workflows](notes/043-git-basics-for-linux-command-line-workflows.md)
- [Containers And Linux Namespaces Introduction](notes/044-containers-and-linux-namespaces-introduction.md)
- [Virtualization And Resource Isolation](notes/045-virtualization-and-resource-isolation.md)
- [Desktop Linux Users Graphics And Accessibility](notes/046-desktop-linux-users-graphics-and-accessibility.md)
- [Remote Linux Administration And Automation](notes/047-remote-linux-administration-and-automation.md)
- [Performance Monitoring Cpu Memory Disk And Network](notes/048-performance-monitoring-cpu-memory-disk-and-network.md)
- [System Maintenance Cleanup And Capacity Planning](notes/049-system-maintenance-cleanup-and-capacity-planning.md)
- [Privacy Permissions And Safe Downloads](notes/050-privacy-permissions-and-safe-downloads.md)
- [Working With Json And Yaml From The Terminal](notes/051-working-with-json-and-yaml-from-the-terminal.md)
- [Process Substitution Xargs And Advanced Pipelines](notes/052-process-substitution-xargs-and-advanced-pipelines.md)
- [Shell Customization Aliases Functions And Prompt](notes/053-shell-customization-aliases-functions-and-prompt.md)
- [Locale Time Zones And Date Time Tools](notes/054-locale-time-zones-and-date-time-tools.md)
- [Printing Devices And Common Desktop Tasks](notes/055-printing-devices-and-common-desktop-tasks.md)
- [Web Server And Service Hosting Fundamentals](notes/056-web-server-and-service-hosting-fundamentals.md)
- [Database Client And Service Management Basics](notes/057-database-client-and-service-management-basics.md)
- [System Hardening And Security Audit Checklist](notes/058-system-hardening-and-security-audit-checklist.md)
- [Capstone Build A Secure Linux Web Server](notes/059-capstone-build-a-secure-linux-web-server.md)
- [Capstone Automate Backups And Health Checks](notes/060-capstone-automate-backups-and-health-checks.md)
- [Glossary Review Exercises Answers And Admin Checklist](notes/061-glossary-review-exercises-answers-and-admin-checklist.md)

## Suggested learning milestones

- Chapters 001–020: understand the system, navigate files, use the shell, and process text.
- Chapters 021–030: manage users, permissions, processes, services, packages, and storage.
- Chapters 031–040: troubleshoot networking, use SSH, write scripts, schedule work, and make backups.
- Chapters 041–050: maintain and secure a system, understand boot, use Git, and monitor performance.
- Chapters 051–061: practice advanced command-line workflows and complete administration projects.

## Official references

- [Linux kernel documentation](https://docs.kernel.org/)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Ubuntu documentation](https://help.ubuntu.com/)
- [Debian documentation](https://www.debian.org/doc/)

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).


