====== Installation procedure for the Raspberry Pi - IP Camera. ======


# This procedure was designed on top of a foundation Raspbian Jessie Stretch image with release date 2018-03-13
# Download the latest Raspbian Jessie Lite image from https://downloads.raspberrypi.org/raspbian_lite_latest
# Unzip your downloaded image, and write it to SD card with win32 disk imager.
# Since we will be needing the ssh server we need to activate it: access your sd card and create an empty file 
# with the name 'ssh' in the root (where u can find cmdlines.txt) folder. (this should be done before your first boot).
# Boot up your SD card in your Raspberry Pi, and Log into the Raspbian Jessie OS, with pi as username and raspberry as password.
# Start executing below commands in sequence.

<WRAP center round box 100%>
Connect the Raspberry Pi with a screen over HDMI, also connect a keyboard.
Alternatively, scan your network for the Raspberry Pi's IP address and ssh into it.
Login with username 'pi' and password 'raspberry'.
We will enable the camera on the device
</WRAP>


raspi-config
  * go to menu option 5 - Interfacing Options
  * press enter on P1 Camera
  * select yes to enable the camera and press enter
  * press enter on ssh Service
  * select yes to enable ssh service and press enter
  * press enter again to confirm
  * set 256MB Graphic Memory
  * press the tab key and press enter on finish
  * accept to reboot the raspberry pi
  * log back in to your raspberry pi

===== Bootstrap - Preparing the Raspbian OS. =====

# Regen our security keys, it's a best practice
<code>
/bin/rm -v /etc/ssh/ssh_host_*
ssh-keygen -t dsa -N "" -f /etc/ssh/ssh_host_dsa_key
ssh-keygen -t rsa -N "" -f /etc/ssh/ssh_host_rsa_key
ssh-keygen -t ecdsa -N "" -f /etc/ssh/ssh_host_ecdsa_key
ssh-keygen -t ed25519 -N "" -f /etc/ssh/ssh_host_ed25519_key
systemctl restart ssh.service
</code>

===== Update Firmware - Making sure that your Raspbian firmware is the latest version. =====

# update raspbian
<code>
apt update && apt -y dist-upgrade
</code>

===== Download a copy of our git repository and extract it. =====

<code>
wget -O /home/pi/RaspberryIPCamera.zip https://github.com/ronnyvdbr/RaspberryIPCamera/archive/v1.8-beta.zip
unzip /home/pi/RaspberryIPCamera.zip -d /home/pi
rm /home/pi/RaspberryIPCamera.zip
mv /home/pi/RaspberryIPCamera* /home/pi/RaspberryIPCamera
</code>

===== Set-up nginx with php support and enable our Raspberry IP Camera website. =====

# Install nginx with php support.
  apt -y install nginx php-fpm
# Disable the default nginx website.
  rm /etc/nginx/sites-enabled/default
# Copy our siteconf into place
<code>
cp /home/pi/RaspberryIPCamera/DefaultConfigFiles/RaspberryIPCamera.Nginx.Siteconf /etc/nginx/sites-available/RaspberryIPCamera.Nginx.Siteconf
</code>
# Lets enable our website
  ln -s /etc/nginx/sites-available/RaspberryIPCamera.Nginx.Siteconf /etc/nginx/sites-enabled/RaspberryIPCamera.Nginx.Siteconf
# Disable output buffering in php.
  sed -i 's/output_buffering = 4096/;output_buffering = 4096/g' /etc/php/7.0/fpm/php.ini
# Set permissions for the config files
<code>
chgrp www-data /home/pi/RaspberryIPCamera/www/RaspberryIPCameraSettings.ini
chmod 664 /home/pi/RaspberryIPCamera/www/RaspberryIPCameraSettings.ini
chgrp www-data /home/pi/RaspberryIPCamera/secret/RaspberryIPCamera.secret
chmod 664 /home/pi/RaspberryIPCamera/secret/RaspberryIPCamera.secret
</code>

===== Install all UV4L components =====

# Add the supplier's repository key to our key database
<code>
curl http://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | apt-key add -
echo "deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/stretch stretch main" | tee -a /etc/apt/sources.list
apt update
</code>
# Now fetch and install the required modules.
<code>
apt -y install uv4l uv4l-raspicam --allow-unauthenticated
</code>
<code>
apt -y install uv4l-raspicam-extras --allow-unauthenticated
</code>
<code>
apt -y install uv4l-server --allow-unauthenticated
</code>
# Let's copy our own config files in place.
<code>
cp /home/pi/RaspberryIPCamera/DefaultConfigFiles/uv4l-raspicam.conf /etc/uv4l/uv4l-raspicam.conf
cp /home/pi/RaspberryIPCamera/DefaultConfigFiles/uv4l-server.conf /etc/uv4l/uv4l-server.conf
sed -i "s/--editable-config-file=\$CONFIGFILE/--server-config-file=\/etc\/uv4l\/uv4l-server.conf/g" /etc/systemd/system/uv4l_raspicam.service
</code>
# Notify systemd of service changes.
  systemctl daemon-reload
# Set some permissions so our web gui can modify the config files.
<code>
chgrp www-data /etc/uv4l/uv4l-raspicam.conf
chmod 664 /etc/uv4l/uv4l-raspicam.conf
</code>

===== Install the RTSP server =====

# we will be compiling software, so install some prerequisite
  apt -y install cmake g++
# first compile the live555 library as a prerequisite
<code>
wget http://www.live555.com/liveMedia/public/live555-latest.tar.gz -O - | tar xvzf -
cd live
./genMakefiles linux
make CPPFLAGS=-DALLOW_RTSP_SERVER_PORT_REUSE=1 install
cd ..
</code>
# clone the rtsp server's git repository, compile and install
<code>
apt -y install git
git clone https://github.com/mpromonet/v4l2rtspserver.git
apt install -y libasound2-dev liblog4cpp5-dev
cd v4l2rtspserver
cmake . && make
make install
</code>
# Put system service file for RTSP server into place
  cp /home/pi/RaspberryIPCamera/DefaultConfigFiles/RTSP-Server.service /etc/systemd/system/RTSP-Server.service
# Notify systemd of a service installation.
  systemctl daemon-reload
# Set the startup for the service to disabled for our default config.
  systemctl disable RTSP-Server.service


===== Set some additional rights and config files =====

# put a sudoers file in the correct location for php shell commands integration
  cp /home/pi/RaspberryIPCamera/DefaultConfigFiles/sudoers_commands /etc/sudoers.d/sudoers_commands
# Put correct security rights on configuration files
<code>
chgrp www-data /etc/timezone
chmod 664 /etc/timezone
chgrp www-data /etc/ntp.conf
chmod 664 /etc/ntp.conf
</code>

===== Make our SD card read only, to preserve it and contribute to system stability =====

# First get rid of some unnecessary pagkages.
<code>
apt -y remove --purge cron logrotate triggerhappy dphys-swapfile fake-hwclock samba-common
apt -y autoremove --purge
</code>
# remove rsyslog and install a memory resident variant
<code>
apt -y remove --purge rsyslog
apt -y install busybox-syslogd
</code>
# now remap some folders to memory temp space
<code>
rm -rf /var/lib/dhcp/ /var/spool /var/lock 
rm /etc/resolv.conf
ln -s /tmp /var/lib/dhcp
ln -s /tmp /var/spool
ln -s /tmp /var/lock
ln -s /tmp/resolv.conf /etc/resolv.conf
rm -rf /var/lib/php/sessions
ln -s /tmp/phpsessions /var/lib/php/sessions
</code>
# configure the boot options to be read-only on next boot
<code>
mount -o remount rw /boot
echo "dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait fastboot noswap" | tee /boot/cmdline.txt
</code>
# we will now edit the fstab file using nano and add 3 more lines like describe below
  vim /etc/fstab
# Our /etc/fstab should look like the one below, copy and paste it
<code>
proc            /proc           proc    defaults              0 0
/dev/mmcblk0p1  /boot           vfat    ro,defaults           0 2
/dev/mmcblk0p2  /               ext4    ro,defaults,noatime   0 1
tmpfs           /var/log        tmpfs   nodev,nosuid          0 0
tmpfs           /var/tmp        tmpfs   nodev,nosuid          0 0
tmpfs           /tmp            tmpfs   nodev,nosuid          0 0
</code>
# Modify service unit of nginx service to create log folder before starting, otherwise error
  sed -i '20i\ExecStartPre=/bin/mkdir /var/log/nginx' /lib/systemd/system/nginx.service
# Modify service unit of php5-fpm service to create a tmp folder to store sessions in, otherwise error
<code>
sed -i '8i\ExecStartPre=/bin/mkdir /tmp/phpsessions' /lib/systemd/system/php7.0-fpm.service
sed -i '9i\ExecStartPre=/bin/chgrp www-data /tmp/phpsessions' /lib/systemd/system/php7.0-fpm.service
sed -i '10i\ExecStartPre=/bin/chmod 775 /tmp/phpsessions' /lib/systemd/system/php7.0-fpm.service
</code>
# reboot your raspberry pi here, check if you are read only
<WRAP center round tip 100%>
reboot
</WRAP>

# log in again and check the mounts
  mount | grep /dev/mmcblk0p2
# your / filesystem should be ro

===== Clean unneeded packages from our design to make the image size smaller for redistribution =====

# Let's clean as much rubbish from our image so we can repack this for internet distribution in a normal size.
<code>
mount -o remount rw /
apt -y install localepurge
localepurge
apt -y remove --purge localepurge
apt -y remove --purge avahi-daemon build-essential nfs-common console-setup curl dosfstools lua5.1 luajit manpages-dev parted python-rpi.gpio python
apt -y autoremove --purge
apt clean
rm -rf /var/swap
</code>

########################################################################################
# Final reboot before we can start using our IP Camera.
# Issue below reboot command to restart your Raspberry Pi.
# The Raspberry Pi is configured for DHCP and will therefore retrieve an IP address
# from the network automatically.
# Use a ping sweep tool to find the IP address of your Raspberry Pi or check out 
# your DHCP server lease table. (or connect your Raspberry Pi with HDMI, login and check
# the IP address with 'ifconfig')
# Lastly, open your browser and enter the IP address in the address bar.
########################################################################################
  reboot

# to check
# add our pi user to www-data group.
# usermod -a -G www-data pi
