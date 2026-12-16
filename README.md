# Ubuntu Server Hardening on AWS EC2

Manual security hardening of an Ubuntu server, measured with Lynis before and after.

## Results

| Stage | Lynis hardening index |
|---|---|
| Baseline (after system updates, before hardening) | **63** |
| After main hardening (Steps 2 to 10) | **70** |
| After acting on Lynis suggestions (Step 12) | **80** |

**Environment:** Ubuntu 26.04.1 LTS, AWS EC2, Lynis 3.1.6

The Lynis score is a guide to configuration quality. It does not prove that a server is secure.

## What was hardened

- Automatic security updates
- Separate admin user, key-only SSH, no root login
- `ufw` firewall allowing only SSH
- fail2ban against repeated login failures
- Kernel network settings
- Unused services, protocols and USB storage disabled
- AppArmor checked, auditd rules added
- Password rules, login banner and extra security tools

## Safety rules

- Keep one SSH window open while changing SSH or firewall settings. Test in a second window.
- Allow SSH in `ufw` before enabling it.
- Take an EBS snapshot before changing SSH.
- Never publish keys, public IP addresses or full Lynis reports.

Replace `PUBLIC_IP` and `C:\path\to\key.pem` with your own values.

---

## Step 0: Launch the server

| Setting | Value |
|---|---|
| AMI | Ubuntu Server LTS |
| Instance type | `t3.micro` or your free-tier type |
| Key pair | ed25519, `.pem` |
| SSH source | My IP only |
| Storage | 8 to 10 GB, encrypted |
| Metadata version | V2 only |

Connect from Windows PowerShell:

```powershell
ssh -i "C:\path\to\key.pem" ubuntu@PUBLIC_IP
```

## Step 1: Update the system

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
ls /var/run/reboot-required      # if the file exists: sudo reboot
apt list --upgradable
systemctl is-enabled unattended-upgrades
```

## Step 2: Take the baseline score

```bash
sudo apt install -y lynis
sudo lynis audit system --quick
sudo cp /var/log/lynis-report.dat ~/lynis-before.dat
sudo chown $USER:$USER ~/lynis-before.dat
grep hardening_index ~/lynis-before.dat
```

## Step 3: Create an admin user

```bash
sudo adduser sohailadmin
sudo usermod -aG sudo sohailadmin
sudo mkdir -p /home/sohailadmin/.ssh
sudo cp ~/.ssh/authorized_keys /home/sohailadmin/.ssh/
sudo chown -R sohailadmin:sohailadmin /home/sohailadmin/.ssh
sudo chmod 700 /home/sohailadmin/.ssh
sudo chmod 600 /home/sohailadmin/.ssh/authorized_keys
sudo cp ~/lynis-before.dat /home/sohailadmin/
sudo chown sohailadmin:sohailadmin /home/sohailadmin/lynis-before.dat
```

Test from a second window. `sudo whoami` must print `root` before you continue.

```powershell
ssh -i "C:\path\to\key.pem" sohailadmin@PUBLIC_IP
```

All later steps run as `sohailadmin`.

## Step 4: Lock down SSH

Take the snapshot first.

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowUsers sohailadmin
ClientAliveInterval 300
ClientAliveCountMax 2
EOF
sudo sshd -t
sudo systemctl reload ssh
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|allowusers"
```

**Check:** login as `sohailadmin` works, and login as `ubuntu` gives `Permission denied`.

## Step 5: Turn on the firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

## Step 6: Install fail2ban

```bash
sudo apt install -y fail2ban
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[sshd]
enabled = true
backend = systemd
maxretry = 4
findtime = 10m
bantime = 1h
EOF
sudo systemctl enable fail2ban
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

## Step 7: Harden kernel network settings

```bash
sudo tee /etc/sysctl.d/99-hardening.conf > /dev/null <<'EOF'
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
EOF
sudo sysctl --system
sysctl net.ipv4.tcp_syncookies net.ipv4.conf.all.rp_filter
```

## Step 8: Remove unneeded services

```bash
sudo ss -tulpn
systemctl list-unit-files --type=service --state=enabled --no-pager
sudo systemctl disable --now open-vm-tools vgauth
sudo systemctl mask --now ModemManager udisks2
systemctl is-active ModemManager open-vm-tools vgauth udisks2
systemctl --failed
```

## Step 9: Check AppArmor

```bash
sudo aa-status
```

## Step 10: Set up auditing

```bash
sudo apt install -y auditd
sudo systemctl enable --now auditd
sudo tee /etc/audit/rules.d/hardening.rules > /dev/null <<'EOF'
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/ssh/sshd_config -p wa -k sshd
-w /etc/ssh/sshd_config.d/ -p wa -k sshd
-w /etc/sudoers -p wa -k sudoers
-w /etc/sudoers.d/ -p wa -k sudoers
EOF
sudo augenrules --load
sudo auditctl -l
sudo touch /etc/passwd
sudo ausearch -k identity -i | tail -n 5
```

## Step 11: Check file permissions and scan again

```bash
ls -l /etc/passwd /etc/shadow /etc/ssh/sshd_config
sudo find / -xdev -perm -4000 -type f 2>/dev/null
sudo find / -xdev -type f -perm -0002 2>/dev/null
sudo lynis audit system --quick
sudo cp /var/log/lynis-report.dat ~/lynis-after.dat
sudo chown $USER:$USER ~/lynis-after.dat
grep hardening_index ~/lynis-before.dat ~/lynis-after.dat
```

## Step 12: Act on Lynis suggestions

List them:

```bash
grep '^suggestion' ~/lynis-after.dat
```

Extra SSH settings and login banner (this disables SSH tunnelling):

```bash
sudo tee -a /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
AllowTcpForwarding no
AllowAgentForwarding no
LogLevel VERBOSE
MaxSessions 2
TCPKeepAlive no
Banner /etc/issue.net
EOF
echo "Authorized access only. Unauthorized access is prohibited and may be prosecuted. All activity is monitored and logged." | sudo tee /etc/issue /etc/issue.net
sudo sshd -t && sudo systemctl reload ssh
```

Disable unused protocols and USB storage:

```bash
for m in dccp sctp rds tipc usb-storage; do echo "install $m /bin/false"; done | sudo tee /etc/modprobe.d/hardening.conf
```

Password rules for new accounts:

```bash
sudo cp /etc/login.defs /etc/login.defs.bak
sudo sed -i -E '/^\s*(PASS_MAX_DAYS|PASS_MIN_DAYS|UMASK)\s/d' /etc/login.defs
printf 'PASS_MAX_DAYS 365\nPASS_MIN_DAYS 1\nUMASK 027\n' | sudo tee -a /etc/login.defs
```

Security tools:

```bash
sudo apt install -y libpam-pwquality libpam-tmpdir apt-listchanges debsums apt-show-versions acct
sudo apt install -y --no-install-recommends rkhunter
sudo systemctl enable --now acct
```

Final scan:

```bash
sudo lynis audit system --quick
sudo cp /var/log/lynis-report.dat ~/lynis-after.dat
sudo chown $USER:$USER ~/lynis-after.dat
grep hardening_index ~/lynis-after.dat
```

## Step 13: Save evidence and clean up

From your PC:

```powershell
scp -i "C:\path\to\key.pem" sohailadmin@PUBLIC_IP:"lynis-before.dat lynis-after.dat" .
```

Then terminate the instance, delete the snapshot, and check for leftover volumes and Elastic IPs.

---

## Problems met and fixes

| Problem | Fix |
|---|---|
| Could not read the copied report | Changed its owner with `chown` |
| First report had no score | Ran the scan again and let it finish |
| SSH key "not accessible" in PowerShell | Used the Windows path, not a `/mnt/...` path |
| Two services stayed active after disabling | Used `systemctl mask --now` |

## Suggestions not applied

| Suggestion | Reason |
|---|---|
| Separate `/home` and `/var` partitions | Needs a different disk layout |
| Change the SSH port | Little benefit with key-only login and restricted source IP |
| GRUB password | Little value for this EC2 lab |
| External log server | Needs a second system |

## Next phases (planned)

1. Manual hardening of RHEL, including SELinux and `firewalld`
2. Ansible playbook for both systems
3. AI-assisted report explainer and pull request review, with a human approving every change