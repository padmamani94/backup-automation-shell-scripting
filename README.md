                                              Automated Backup Framework using Bash & AWS S3

                                A production-ready Bash automation script that performs secure backups of important directories, compresses them into a timestamped archive, uploads the backup to Amazon S3, maintains backup retention, and logs every operation for auditing and troubleshooting.

Project Overview

Managing server backups manually is time-consuming and error-prone. This project automates the entire backup lifecycle by creating compressed archives, securely storing them in Amazon S3, cleaning up older backups based on a retention policy, and generating detailed execution logs.

The script is suitable for Linux administrators, AWS Cloud Engineers, and DevOps Engineers who want a reliable backup automation solution.

Features

- Automated backup creation
- Timestamp-based backup naming
- Compressed archive generation using tar & gzip
- Automatic upload to Amazon S3
- Backup retention management
- Automatic cleanup of old backups
- Comprehensive logging
- Error handling using `set -e`
- Modular Bash functions
- Production-ready script structure

Technologies Used

- Bash Shell Scripting
- Linux
- AWS CLI
- Amazon S3
- tar
- gzip
- awk
- du

Project Structure

backup-automation/
│
├── backup_automation.sh
├── README.md

Prerequisites

Before running the script, ensure the following are installed and configured:

- Linux Operating System
- Bash Shell
- AWS CLI
- AWS Account
- Configured IAM User
- Amazon S3 Bucket
- Valid AWS Credentials

Configuration

Update the following variables inside the script according to your environment.

Backup Directory

BACKUP_ROOT="$HOME/backups"

S3 Bucket

S3_BUCKET="s3://your-backup-bucket"

Backup Retention

RETENTION_COUNT=7

Source Directories

SOURCE_DIRECTORIES=(
    "$HOME/backup_lab/etc"
    "$HOME/backup_lab/nginx"
    "$HOME/backup_lab/app_configs"
)

Replace the sample directories with your production paths.

Example:

/etc
/etc/nginx
/opt/app/config


Installation

Clone the repository               git clone https://github.com/yourusername/backup-automation.git

Navigate to the project            cd backup-automation

Make the script executable         chmod +x backup_automation.sh

Execution

Run the script                    ./backup_automation.sh


Workflow:

Start
   │
   ▼
Validate Source Directories
   │
   ▼
Create Backup Directory
   │
   ▼
Generate Compressed Archive
   │
   ▼
Verify Backup Creation
   │
   ▼
Upload Backup to Amazon S3
   │
   ▼
Delete Old Backups
   │
   ▼
Generate Summary
   │
   ▼
Finish

 
AWS S3 Integration

The script uploads backups using AWS CLI         aws s3 cp backup.tar.gz s3://your-backup-bucket/


Before running, configure AWS CLI                aws configure

Provide:

- AWS Access Key ID
- AWS Secret Access Key
- Default Region
- Output Format


Backup Naming Convention

Each backup is automatically timestamped.

Example:

server_backup_2026-07-05_10-30-15.tar.gz

This prevents overwriting previous backups.

Logging

Execution logs are stored in:

~/backups/backup.log


Logs include:

- Backup start time
- Archive creation
- Upload status
- Cleanup operations
- Backup summary
- Errors

Sample Output

================================================
BACKUP PROCESS STARTED
================================================

Creating Backup Archive...

Backup Archive Created Successfully

Uploading Backup to AWS S3...

Backup Uploaded Successfully

Cleaning Old Backups...

Deleting Old Backup:
server_backup_2026-06-20.tar.gz

================================================
BACKUP PROCESS COMPLETED SUCCESSFULLY
================================================

Backup Location:
/home/ec2-user/backups/server_backup_2026-07-05.tar.gz

Backup Size:
245 MB

Backup Retention Policy:

The script automatically keeps only the latest 7 backups.

Older backups are removed automatically.

Example:

Latest Backup  ✓
Latest Backup  ✓
Latest Backup  ✓
Latest Backup  ✓
Latest Backup  ✓
Latest Backup  ✓
Latest Backup  ✓

Older Backup    Deleted
Older Backup    Deleted


Error Handling

The script includes robust error handling.

Features include:

- Immediate exit on failures
- Directory validation
- Backup verification
- AWS upload verification
- Error logging

Uses:

set -e


Automating with Cron:

Run every day at 1:00 AM

0 1 * * * /home/ec2-user/scripts/backup_automation.sh

Commands Used

- tar
- gzip
- aws s3 cp
- mkdir
- rm
- ls
- du
- awk
- date
- Bash Functions
- Arrays
- Loops
- Conditional Statements

Future Enhancements:

- Email notifications
- Slack/MS Teams alerts
- Incremental backups
- Backup encryption using GPG
- Backup verification checksum
- Multi-region S3 replication
- CloudWatch monitoring
- Restore automation
- Backup scheduling configuration
- AWS SNS notifications

Learning Outcomes:

This project demonstrates practical experience with:

- Linux Administration
- Bash Shell Scripting
- Backup Automation
- AWS S3 Integration
- AWS CLI
- Infrastructure Automation
- Production Support
- File Compression
- Error Handling
- Logging
- DevOps Automation

Author
Padmavathi M
AWS Cloud & DevOps Engineer

