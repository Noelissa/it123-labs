 IT 123 – Week 5 Laboratory
 System Initialization and Service Management

Operating System: Ubuntu Server  
Username: student  
Laboratory: Week 5

---

Part 1 – Exploring the Boot Process

Commands Used

1. Check Current Boot Target
systemctl get-default

Checks the default boot target of Ubuntu Server.

Output: graphical.target

2. List Available Targets
systemctl list-units --type=target

Displays the available system targets.

3. Switch to Rescue Mode
sudo systemctl isolate rescue.target

Switches Ubuntu to rescue mode for maintenance.

4. Return to Normal Mode
systemctl isolate multi-user.target

Returns the system to normal multi-user mode.

Result: Successfully entered rescue mode and returned to normal mode.

---

Part 2 – Service Management

Commands Used

1. Check Running Services
systemctl list-units --type=service --state=running

Displays all currently running services.

2. Check SSH Service
systemctl status ssh

Checks the current status of the SSH service.

3. Stop SSH Service
sudo systemctl stop ssh

Stops the SSH service.

4. Restart SSH Service
sudo systemctl restart ssh

Restarts the SSH service.

5. Start SSH Service
sudo systemctl start ssh

Starts the SSH service.

6. Enable SSH at Boot
sudo systemctl enable ssh

Allows SSH to start automatically during system boot.

7. Disable SSH at Boot
sudo systemctl disable ssh

Prevents SSH from starting automatically during system boot.

8. Verify SSH Configuration
systemctl is-enabled ssh

Checks whether SSH is enabled or disabled at boot.

Result: Successfully managed the SSH service by starting, stopping, restarting, enabling, and disabling it.

---

Part 3 – Troubleshooting Services

Commands Used

1. Stop SSH Service
sudo systemctl stop ssh

Stops the SSH service to simulate a service problem.

2. Check Service Status
systemctl status ssh

Checks whether the SSH service is active or inactive.

Expected Output:`inactive (dead)`

3. Check Service Logs
journalctl -u ssh --since "5 minutes ago"

Displays recent logs related to the SSH service.

4. Start SSH Service
sudo systemctl start ssh

Starts the SSH service again to restore its operation.

Result: Successfully checked the service status, viewed its logs, and started the SSH service again.

---

Part 4 – Optional Windows Server Exercise

This activity was optional and was not performed.

---

Part 5 – Student Exercise

1. Update Ubuntu Packages
sudo apt update

Updates the package information from Ubuntu repositories.

2. Check Internet Connection
ping -c 4 8.8.8.8

Tests the internet connection using an IP address.

3. Check DNS Connection
ping -c 4 google.com

Checks if Ubuntu can resolve website names.

4. Check DNS Configuration
resolvectl status

Displays the current DNS configuration.

5. Configure DNS Server
sudo resolvectl dns enp0s3 8.8.8.8

Sets Google DNS for the network interface.

6. Install Apache2 and VSFTPD
sudo apt install apache2 vsftpd -y

Installs the Apache2 web server and VSFTPD service.

7. Enable Apache2
sudo systemctl enable apache2

Configures Apache2 to start automatically during boot.

8. Disable VSFTPD
sudo systemctl disable vsftpd

Prevents VSFTPD from starting automatically during boot.

9. Verify Apache2
systemctl is-enabled apache2

Expected Output: `enabled`

10. Verify VSFTPD

systemctl is-enabled vsftpd

Expected Output: `disabled`

11. Reboot Ubuntu Server

sudo reboot

Restarts Ubuntu Server to verify the service configuration.



Conclusion

In this laboratory, I learned how to explore the Linux boot process and manage services using systemctl commands. I practiced starting, stopping, restarting, enabling, and disabling services. I also learned how to check service logs and troubleshoot connection problems. Lastly, I installed Apache2 and VSFTPD and configured their startup settings. This activity helped me understand how to manage services in Ubuntu Server.
