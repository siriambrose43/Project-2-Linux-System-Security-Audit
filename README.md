# Project 2 - Linux System Security Audit

## Objective
Perform a basic security audit on a Linux system using Linux commands to understand system information, file system navigation, users, permissions, processes, logs and basic troubleshooting.

## Environment
- Operating System: Kali Linux
- Virtual Machine: VirtualBox
- Terminal: Bash

## Commands Used

### Task 1 - System Information
- hostname
- hostnamectl
- uname -a
- cat /etc/os-release

### Task 2 - File System Navigation
- pwd
- ls
- ls -la
- cd /home
- cd /etc
- cd /var/log

### Task 3 - Users and Groups
- whoami
- id
- cat /etc/passwd
- groups

### Task 4 - File Permissions
- touch project.txt
- ls -l
- chmod 755 project.txt
- chmod 644 project.txt

### Task 5 - Process Monitoring
- ps aux
- top

### Task 6 - Log Analysis
- journalctl

### Task 7 - Security Audit
- find / -perm -4000 2>/dev/null

### Task 8 - Basic Troubleshooting
- df -h
- free -h
- du -sh /home

## Observations
- System information can be obtained using Linux commands.
- Linux uses a hierarchical file system.
- Every user has a unique UID and belongs to one or more groups.
- File permissions control access to files.
- Running processes can be monitored using ps and top.
- System logs help identify login and authentication events.
- SUID files execute with the owner's permissions and can pose security risks if misused.
- Disk space and memory usage can be monitored using Linux commands.

## Challenges Faced
- Switching between the terminal and desktop.
- Understanding Linux commands and file permissions.
- Learning how to navigate different system directories.

## Conclusion
This project helped me understand Linux system administration, security auditing, user management, file permissions, process monitoring, log analysis and basic troubleshooting.<img width="643" height="452" alt="WhatsApp Image 2026-08-05 at 9 10 35 PM" src="https://github.com/user-attachments/assets/27fee4fe-67cc-44b4-ad6a-bae05fb37415" />
<img width="952" height="800" alt="WhatsApp Image 2026-08-05 at 9 10 22 PM" src="https://github.com/user-attachments/assets/6f8180e7-a3e2-40a4-8c81-697795ed4bce" />
<img width="1600" height="644" alt="project2" src="https://github.com/user-attachments/assets/437dfb94-7468-48e7-bc5c-eb3f365542f9" />
<img width="886" height="338" alt="WhatsApp Image 2026-08-05 at 9 10 10 PM" src="https://github.com/user-attachments/assets/b2b6239a-bb9a-43d2-8bd0-64c3b12db954" />
<img width="247" height="291" alt="certificate" src="https://github.com/user-attachments/assets/2bf4eb7c-7c0c-4d19-9005-905aeb783fb3" />
