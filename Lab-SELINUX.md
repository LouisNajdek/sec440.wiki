sudo yum install httpd

vi /etc/httpd/conf/conf.d, change listen port to 8080

sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp

Create the following user accounts- `regularuser
switcheduser
guestuser
restrictedduser`

 And install the following packages `sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans`

Use ls -lZ to view SELinux information

restorecon will restore default SELinux for file in directory 