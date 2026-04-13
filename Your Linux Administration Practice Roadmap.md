# 1) User & Group Management
                              Creating users
                              sudo adduser alice
                              
                              Creating groups
                              sudo addgroup devops
                              
                              Adding/removing users from groups
                              sudo usermod -aG devops alice
                              
                              Managing passwords
                              sudo passwd alice
                              
                              Understanding /etc/passwd, /etc/shadow, /etc/group
                              cat /etc/passwd | grep alice

# 2) File Permissions (chmod, chown, ACLs)
                              rwx permissions
                              touch report.txt
                              chmod 640 report.txt
                              
                              chmod numeric vs symbolic
                              sudo chown alice:devops report.txt
                              
                              chown & chgrp
                              setfacl -m u:bob:r report.txt
                              
                              ACLs with setfacl and getfacl
                              getfacl report.txt
# 3) Systemd Services
                              Starting/stopping services
                              sudo systemctl status ssh
                              
                              Enabling services at boot
                              sudo systemctl restart ssh
                              
                              Checking logs
                              sudo systemctl enable nginx
                              
                              Creating a custom service
                              sudo journalctl -u ssh --since "10 min ago"

# 4) Networking (IP, DNS, routing)
                              Checking IP configuration
                              ip a
                              
                              DNS resolution
                              ip r
                              
                              Routing table
                              cat /etc/resolv.conf
                              
                              Testing connectivity
                              ping google.com
                              nslookup microsoft.com

# 5) Package Management (apt, yum, dnf)
                              Exercises (Ubuntu/Debian)
                              Installing packages
                              sudo apt update
                              
                              Updating the system
                              sudo apt install nginx
                              
                              Searching for packages
                              apt search docker
                              
                              Removing packages
                              sudo apt remove nginx

                              🧪 Exercises (CentOS/RHEL/Rocky)
                              sudo dnf install httpd
                              dnf search python
                              sudo dnf remove httpd
# 6) Logs & Troubleshooting
                              System logs
                              sudo journalctl -xe
                              
                              Application logs
                              sudo tail -f /var/log/syslog
                              
                              Kernel logs
                              sudo tail -f /var/log/messages
                              Using journalctl
                              
# 7) SSH & Key‑Based Authentication
                                Generating SSH keys
                                ssh-keygen -t rsa -b 4096
                                
                                Copying keys to a server
                                ssh-copy-id user@server
                                
                                Disabling password login
                                sudo nano /etc/ssh/sshd_config
                                # set PasswordAuthentication no
                                
                                Understanding ~/.ssh/authorized_keys
                                sudo systemctl restart ssh
# 8) Cron Jobs
                                  Creating scheduled tasks
                                  crontab -e
                                  
                                  Editing crontab
                                  
                                  Logging cron output
# 9) Disk Management (LVM, partitions, fstab)
                                  Listing disks
                                  lsblk
                                  
                                  Creating partitions
                                  sudo fdisk /dev/sdb
                                  
                                  Creating LVM PV → VG → LV
                                  sudo pvcreate /dev/sdb1
                                  sudo vgcreate vgdata /dev/sdb1
                                  sudo lvcreate -n lvdata -L 5G vgdata
                                  
                                  Mounting filesystems
                                  sudo mkfs.ext4 /dev/vgdata/lvdata
                                  
                                  Editing /etc/fstab
                                  sudo mkdir /data
                                  sudo mount /dev/vgdata/lvdata /data
