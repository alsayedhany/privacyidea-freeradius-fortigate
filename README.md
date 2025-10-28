# PrivacyIDEA + FreeRADIUS + FortiGate Integration

A complete guide for implementing Two-Factor Authentication (2FA) using PrivacyIDEA, FreeRADIUS, and FortiGate firewall integration with Active Directory.

## 🎯 Overview

This project provides step-by-step instructions for deploying a robust 2FA solution that integrates:
- **PrivacyIDEA**: Multi-factor authentication server
- **FreeRADIUS**: RADIUS server for authentication requests
- **FortiGate**: Firewall with RADIUS client configuration
- **Active Directory**: User directory and authentication backend

## 📋 Prerequisites

### System Requirements
- Ubuntu 22.04 LTS server
- Active Directory environment
- FortiGate firewall
- Network connectivity between all components

### Active Directory Setup
Create a service account with read-only permissions:
- **Username**: `svc_privacyidea` (or your preferred service account name)
- **Password**: Use a strong password (minimum 16 characters)
- **Permissions**: Read-only access to AD users and groups

## 🚀 Installation Guide

### 1. Install PrivacyIDEA

#### Add Repository
```bash
# Download and import GPG key
wget https://lancelot.netknights.it/NetKnights-Release.asc
gpg --import --import-options show-only --with-fingerprint NetKnights-Release.asc
sudo mv NetKnights-Release.asc /etc/apt/trusted.gpg.d/

# Add repository
echo "deb http://lancelot.netknights.it/community/jammy/stable jammy main" | sudo tee /etc/apt/sources.list.d/privacyidea-community.list
```

#### Install Package
```bash
sudo apt update
sudo apt install privacyidea-apache2
```

#### Create Admin User
```bash
pi-manage admin add admin
# You'll be prompted to set a password
```

### 2. Configure PrivacyIDEA

#### Create LDAP Resolver
1. Login to PrivacyIDEA WebUI: `https://<your-server-ip>/`
2. Navigate to **Config > Users > New LDAP Resolver**
3. Configure with your Active Directory details:
   - **Server URI**: `ldap://your-dc-server.example.com`
   - **Base DN**: `DC=example,DC=com`
   - **Bind DN**: `CN=svc_privacyidea,OU=Service Accounts,DC=example,DC=com`
   - **Bind Password**: Your service account password
4. Click **Test LDAP Resolver** to verify connectivity
5. **Save** the resolver

#### Create Realm
1. Navigate to **Config > Realms > Create Realm**
2. Select the LDAP resolver created in the previous step
3. Set as default realm if desired
4. **Save**

### 3. Configure Policies

Create the following policies for proper functionality:

#### Policy 1: AD Authentication
- **Name**: `AD-Auth`
- **Scope**: Authentication
- **Action**: `otppin=userstore`
- **Description**: Allows authentication with AD password + OTP

#### Policy 2: Self-Service
- **Name**: `SelfService`
- **Scope**: Self-service
- **Template**: Use `selfservice1` template
- **Actions**: 
  - Permissions: `assign`, `delete`, `reset`, `resync`
  - Enrollment: `totp`
- **Description**: End-user enrollment permissions

#### Policy 3: User Details
- **Name**: `UserDetails`
- **Scope**: WebUI
- **Action**: Enable user details display

#### Policy 4: Helpdesk Admin
- **Name**: `Helpdesk-admin`
- **Scope**: Admin
- **Action**: Configure helpdesk permissions
- **Description**: Permissions for helpdesk users

#### Policy 5: Admin
- **Name**: `Admin`
- **Scope**: Admin
- **Action**: Full administrative access

#### Policy 6: Hide Welcome Screen
- **Name**: `hide_welcome`
- **Scope**: WebUI
- **Action**: `hide_welcome=true`

#### Policy 7: Limit One Token Per User
- **Name**: `limit_one_token_per_user`
- **Scope**: Enrollment
- **Action**: `max_token_per_user=1`

### 4. Install and Configure FreeRADIUS

#### Install Package
```bash
sudo apt-get install privacyidea-radius
```

#### Configure RADIUS Clients
Edit `/etc/freeradius/3.0/clients.conf` and add your FortiGate firewall:

```conf
client fortigate {
    ipaddr = 192.168.1.10
    secret = YourStrongRADIUSSecret123!
    require_message_authenticator = yes
}
```

Replace:
- `192.168.1.10` with your FortiGate IP address
- `YourStrongRADIUSSecret123!` with a strong shared secret (save this for FortiGate configuration)

#### Configure PrivacyIDEA RADIUS Plugin
Edit `/etc/privacyidea/rlm_perl.ini`:

```ini
[Default]
URL = https://localhost/validate/check
SSL_CHECK = false

[Mapping user]

[Attribute Fortinet-Group-Name]
dir = user
userAttribute = groups
regex = CN=([A-Za-z0-9 _\.-]+),.*DC=example,DC=com
radiusAttribute = Fortinet-Group-Name

[Attribute Class]

[Attribute Filter-Id]

[AttributeMapping]
```

**Note**: Replace `DC=example,DC=com` with your actual domain components.

#### Restart FreeRADIUS
```bash
sudo systemctl restart freeradius
sudo systemctl status freeradius
```

### 5. Configure FortiGate

#### Add RADIUS Server
1. Navigate to **User & Authentication > RADIUS Servers > Create New**
2. Configure:
   - **Name**: `PrivacyIDEA-RADIUS`
   - **Server Name/IP**: `<FreeRADIUS-Server-IP>`
   - **Server Secret**: Same secret from `clients.conf`
   - **Authentication Method**: PAP
3. **Test Connectivity** with a user account

#### Create User Groups
1. Navigate to **User & Authentication > User Groups > Create New**
2. Configure:
   - **Name**: Choose descriptive name (e.g., `VPN-Users`)
   - **Type**: Remote Group
   - **Remote Server**: Select your RADIUS server
3. **Save**

### 6. End-User Enrollment

#### User Self-Enrollment Process
1. Users login to PrivacyIDEA WebUI: `https://<server-ip>/`
2. Authenticate with Active Directory credentials
3. Select **Enroll Token** from the left menu
4. Click **Enroll Token** and choose **TOTP**
5. Scan QR code with Google Authenticator or similar app
6. Verify the token works

## 🔧 Administration

### Access Database
View database connection string:
```bash
cat /etc/privacyidea/pi.cfg | grep SQLALCHEMY_DATABASE_URI
```

Connect to database:
```bash
mysql -u pi -p pi
# Enter the password from the connection string
```

### Testing Authentication
Test RADIUS authentication from command line:
```bash
# Install radtest if not available
sudo apt-get install freeradius-utils

# Test authentication (password+OTP)
radtest username password+123456 localhost 0 testing123
```

Replace:
- `username` with an enrolled user
- `password` with their AD password
- `123456` with current OTP code
- `testing123` with your RADIUS secret

## 🔒 Security Considerations

1. **Strong Passwords**: Use complex passwords for all service accounts
2. **Firewall Rules**: Restrict access to RADIUS ports (1812/1813) to authorized sources only
3. **SSL/TLS**: Consider enabling SSL certificate verification in production
4. **Regular Updates**: Keep all components updated with security patches
5. **Backup**: Regularly backup PrivacyIDEA database and configuration files
6. **Monitoring**: Enable logging and monitor authentication attempts

## 📁 Project Structure

```
privacyidea-freeradius-fortigate/
├── README.md
├── docs/
│   ├── installation.md
│   ├── configuration.md
│   ├── troubleshooting.md
│   └── security.md
├── configs/
│   ├── clients.conf.example
│   ├── rlm_perl.ini.example
│   └── policy-templates.json
└── scripts/
    ├── backup.sh
    ├── test-radius.sh
    └── user-enrollment-guide.pdf
```

## 🐛 Troubleshooting

### Common Issues

**FreeRADIUS not starting**
```bash
# Check configuration syntax
sudo freeradius -X
# Check logs
sudo tail -f /var/log/freeradius/radius.log
```

**Authentication fails**
- Verify user is enrolled in PrivacyIDEA
- Check AD connectivity from PrivacyIDEA
- Verify RADIUS shared secret matches on both sides
- Check firewall rules between components

**LDAP connection issues**
- Verify service account credentials
- Check network connectivity to Domain Controller
- Verify LDAP Base DN is correct

## 📚 Additional Resources

- [PrivacyIDEA Documentation](https://privacyidea.readthedocs.io/)
- [FreeRADIUS Documentation](https://freeradius.org/documentation/)
- [FortiGate RADIUS Configuration Guide](https://docs.fortinet.com/)

## 📄 License

This project documentation is provided as-is for educational and deployment purposes.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## ✨ Acknowledgments

- NetKnights for PrivacyIDEA
- FreeRADIUS Project
- Fortinet Community
