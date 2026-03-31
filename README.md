OSS Audit Project
Student Details
Name: Nandesh.S
Registration Number: 24BCG10124
Course: Open Source Software (OSS)
Project Title: Open Source Audit
Chosen Software
Software: Git
Category: Version Control System
License: GNU General Public License (GPL v2)
Project Description
This project is a detailed audit of an open-source software system. It explores the philosophy, licensing, ecosystem, and Linux integration of the chosen software (Git).

The project also includes five shell scripts that demonstrate practical Linux and Bash scripting skills such as system inspection, automation, file handling, and user interaction.

Repository Structure
oss-audit/
│
├── script1.sh   # System Identity Report
├── script2.sh   # FOSS Package Inspector
├── script3.sh   # Disk and Permission Auditor
├── script4.sh   # Log File Analyzer
├── script5.sh   # Open Source Manifest Generator
│
└── README.md
Requirements
Linux OS (Ubuntu recommended)

Bash shell

Basic Linux utilities:

uname, whoami, uptime
dpkg, apt
grep, awk, cut
du, ls
Git installed

Install Git if needed:

sudo apt update
sudo apt install git -y
How to Run Scripts
Step 1: Give Permission
chmod +x *.sh
Script 1: System Identity Report
Displays system information like kernel, user, uptime, and OS details.

./script1.sh
Script 2: FOSS Package Inspector
Checks if Git is installed and displays version and details.

./script2.sh
Script 3: Disk and Permission Auditor
Analyzes system directories for storage usage and permissions.

./script3.sh
Script 4: Log File Analyzer
Counts occurrences of a keyword (default: "error") in a log file.

./script4.sh /var/log/syslog
Optional keyword:

./script4.sh /var/log/syslog warning
Script 5: Open Source Manifest Generator
Generates a personalized open-source philosophy statement.

./script5.sh
Script Descriptions
Script	Description
script1.sh	Displays system identity and OS details
script2.sh	Checks installation and details of Git
script3.sh	Audits directories for permissions and disk usage
script4.sh	Analyzes log files for specific keywords
script5.sh	Generates a custom open-source manifesto
Learning Outcomes
Understanding open-source philosophy and licensing

Working with Linux command-line tools

Writing shell scripts using:

Variables
Loops
Conditionals
Case statements
Automating system tasks

Notes
All scripts are written for educational purposes
Tested on Ubuntu Linux
Each script includes comments explaining its functionality
Conclusion
This project demonstrates how open-source tools like Git are deeply integrated into modern computing. It also highlights the importance of Linux skills and automation in understanding and contributing to open-source ecosystems.

