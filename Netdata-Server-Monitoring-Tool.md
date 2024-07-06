# **Installing Netdata on CentOS 8**

**Netdata** helps you monitor your computer or server in real-time. It shows CPU usage, RAM usage, and network data speed, making identifying and fixing issues quickly easy.

Install EPEL Repo,
~~~
dnf install epel-release -y
~~~
Output:

Install the required packages,
~~~
dnf install git libuuid-devel autoconf automake pkgconfig zlib-devel curl findutils libmnl gcc make -y
~~~

Clone Netdata from gituhub,
~~~
git clone https://github.com/netdata/netdata.git --depth=100
~~~
## Build and Install Netdata

Switch to Netdata directory and install required packages,
~~~
cd netdata
~~~
./packaging/installer/install-required-packages.sh --non-interactive --dont-wait netdata

Run the following script to build and install Netdata.
~~~
./netdata-installer.sh
~~~
Once the installation is complete, you can start and enable the Netdata and verify the status.
~~~
systemctl start netdata

systemctl enable netdata

systemctl status netdata
~~~
Firewall Configuration

Netdata listens on port 19999 by default, enabling ports in firewall to use Netdata from the browser.
~~~
firewall-cmd --permanent --add-port=19999/tcp
firewall-cmd --reload
~~~
Netdata Dashboard

Enter the following URL on the browser to access the Netdata dashboard.

http://<IP address here>:19999/



