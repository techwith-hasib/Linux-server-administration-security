Module 1: Linux User, Group & Permission Management

1. Project Overview

Configured Linux user accounts, groups, directory ownership, and access permissions on Ubuntu Server 24.04.4 LTS.

2. Environment

- Operating System: Ubuntu Server 24.04.4 LTS
- Platform: Oracle VirtualBox
- Filesystem: ext4

3. Implementation

User and Group Management

- Created Linux group: `it-support`
- Created users: `itadmin` and `support1`
- Added both users to the `it-support` group.

Shared Directory Configuration

- Directory: `/srv/it-support`
- Owner: `root`
- Group: `it-support`
- Permission: `2770`

Permission Configuration

Used the Setgid bit to ensure newly created files inherit the parent directory's group ownership.

4. Testing and Verification

- Verified group membership.
- Verified authorized file creation by `support1` and `itadmin`.
- Verified group inheritance on newly created files.
- Tested unauthorized access using the `nobody` account.
- Confirmed that unauthorized file creation fails with `Permission denied` under `2770` permissions.

5. Troubleshooting

Initially, incorrect directory ownership and permissions caused access issues.

Resolved the issue using:

```bash
sudo chown root:it-support /srv/it-support
sudo chmod 2770 /srv/it-support
```

Also confirmed that the original `hasib` account was not a member of `it-support`, explaining why it could not directly access the restricted directory.

6. Skills Demonstrated
- Linux user and group administration
- File and directory permissions
- Ownership management
- Setgid configuration
- Access control testing
- Basic Linux troubleshooting
