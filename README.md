## Secure EC2 Management Using AWS Systems Manager

This project demonstrates how to manage Amazon EC2 instances
without SSH access, using AWS Systems Manager Run Command.

### Scenario
Security policies do not allow direct SSH access or bastion hosts.
The solution uses IAM Roles and SSM Agent to run remote commands securely.

### Services Used
- Amazon EC2
- AWS Systems Manager (Run Command)
- AWS IAM

### What was done
- Created IAM role for SSM access
- Launched EC2 instance without key pair
- Updated SSM Agent remotely
- Executed shell commands using Run Command
- Terminated resources after use

### Key Learnings
- Secure access without SSH
- Infrastructure management best practices
- Cost and security awareness