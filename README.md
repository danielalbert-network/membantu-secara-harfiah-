# membantu-secara-harfiah-

!router 1
!ini untuk sumber internet

ena
conf t
int se2/0
ip add 172.168.100.10 255.255.255.0
no sh

!ini untuk ke client(pc)

int fa0/0
ip add 10.10.10.1 255.255.255.248
no sh

!ini untuk ke bawah

int fa1/0
no sh

int fa1/0.100
encap dot1q 100
ip add 172.168.10.1 255.255.255.248

int fa1/0.200
encap dot1q 200
ip add 192.168.10.1 255.255.255.248

ip dhcp pool vlan100
net 172.168.10.0 255.255.255.248
def 172.168.10.1
dns-server 192.168.10.2

ip dhcp pool vlan200
net 192.168.10.0 255.255.255.248
def 192.168.10.1
dns-server 192.168.10.2

ip dhcp excluded-address 172.168.10.1
ip dhcp excluded-address 192.168.10.1

ip route 192.168.200.0 255.255.255.0 172.168.10.2

!switch 

ena 
conf t
vlan 100
name vlan100
vlan 200
name vlan200

!ini menuju ke arah hp

int fa2/1
sw m a
sw a vlan 100

int fa1/1
sw m a 
sw a vlan 200

int fa0/1
sw m t

!router 2

ena
conf t
int fa0/0
ip add 172.168.10.2 255.255.255.248
no sh

int fa1/0
ip add 192.168.200.1 255.255.255.0
no sh

ip dhcp pool ap
net 192.168.200.0 255.255.255.0
def 192.168.200.1
dns-server 192.168.10.2

ip route 10.10.10.0 255.255.255.248 172.168.10.1
ip route 192.168.10.0 255.255.255.248 172.168.10.1















#!/bin/bash
clear

# 1. Repository & Update/Upgrade
# Fungsinya: Memastikan Debian mencari aplikasi ke server resmi & memperbarui semua sistem ke versi terbaru.
echo "[1/10] Update & Upgrade System..."
cat <<EOF > /etc/apt/sources.list
deb http://deb.debian.org/debian bookworm contrib main non-free-firmware
deb http://deb.debian.org/debian bookworm-updates contrib main non-free-firmware
deb http://deb.debian.org/debian bookworm-backports contrib main non-free-firmware
deb http://security.debian.org/debian-security bookworm-security contrib main non-free-firmware
EOF
apt update

# 2. Install Paket
# Fungsinya: Menginstall "mesin" utama: Web Server (Apache), Database (MariaDB), DNS (Bind9), dan Bahasa Pemrograman (PHP).
echo "[2/10] Install Paket Pendukung..."
apt install openssh-server bind9 dnsutils apache2 php php-cli php-fpm php-mysql php-xml php-curl php-zip php-gd php-intl php-mbstring php-soap php-bcmath php-opcache php-ldap php-redis php-imagick unzip git mariadb-client mariadb-server wget -y

# 3. Konfigurasi DNS (Bind9)
# Fungsinya: Membuat "buku telepon" agar IP 192.168.7.3 bisa dipanggil dengan nama bintangukk.com.
echo "[3/10] Konfigurasi DNS bintangukk.com..."
cat <<EOF >> /etc/bind/named.conf
zone "bintangukk.com" {
    type master;
    file "/etc/bind/db.bintang";
};
zone "7.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192";
};
EOF

# Forward: Mengarahkan Nama ke IP
cat <<EOF > /etc/bind/db.bintang
\$TTL 604800
@   IN  SOA bintangukk.com. root.bintangukk.com. (
            2       ; Serial
            604800  ; Refresh
            86400   ; Retry
            2419200 ; Expire
            604800 )    ; Negative Cache TTL
;
@   IN  NS  bintangukk.com.
@   IN  A   192.168.7.3
ns  IN  A   192.168.7.3
EOF

# Reverse: Mengarahkan IP ke Nama
cat <<EOF > /etc/bind/db.192
\$TTL 604800
@   IN  SOA bintangukk.com. root.bintangukk.com. (
            1       ; Serial
            604800  ; Refresh
            86400   ; Retry
            2419200 ; Expire
            604800 )    ; Negative Cache TTL
;
@   IN  NS  bintangukk.com.
3   IN  PTR bintangukk.com.
EOF

# 4. Resolver & Restart DNS
# Fungsinya: Memberitahu sistem Debian agar bertanya ke dirinya sendiri saat mencari domain danielukk.com.
echo "[4/10] Setting DNS Resolver..."
echo "nameserver 192.168.7.3" > /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
systemctl restart bind9

# 5. Database Setup
# Fungsinya: Membuat gudang data (database) untuk menyimpan user, nilai, dan materi Moodle.
echo "[5/10] Setup MariaDB..."
mysql -u root <<EOF
CREATE DATABASE moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodleuser'@'localhost' IDENTIFIED BY 'admin123';
GRANT ALL PRIVILEGES ON moodle.* TO 'moodleuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
EOF

# 6. Extract Moodle
# Fungsinya: Membongkar file instalasi Moodle ke folder web server (/var/www/html).
echo "[6/10] Ekstrak Moodle..."
if [ -f "/home/ukk/moodle-latest-501.tgz" ]; then
    tar -zxvf /home/ukk/moodle-latest-501.tgz -C /var/www/html/
elif [ -f "/home/halo/moodle-latest-501.tgz" ]; then
    tar -zxvf /home/halo/moodle-latest-501.tgz -C /var/www/html/
else
    cd /var/www/html/
    wget https://download.moodle.org/download.php/direct/stable403/moodle-latest-403.tgz
    tar -zxvf moodle-latest-403.tgz
fi

# 7. Permissions
# Fungsinya: Memberikan izin akses agar web server (www-data) bisa menulis dan membaca file Moodle.
echo "[7/10] Setting Permissions..."
mkdir -p /var/moodledata
chown -R www-data:www-data /var/moodledata
chown -R www-data:www-data /var/www/html/moodle
chmod -R 777 /var/moodledata

# 8. Apache Configuration
# Fungsinya: Mengatur Apache agar website yang muncul adalah Moodle, bukan halaman "It Works" bawaan Debian.
echo "[8/10] Setting Apache..."
cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/moodle.conf
sed -i 's|DocumentRoot /var/www/html|DocumentRoot /var/www/html/moodle/public|' /etc/apache2/sites-available/moodle.conf
sed -i '/DocumentRoot/i \    ServerName danielukk.com' /etc/apache2/sites-available/moodle.conf

/usr/sbin/a2dissite 000-default.conf
/usr/sbin/a2ensite moodle.conf

# 9. PHP Config
# Fungsinya: Menaikkan limit input data agar proses instalasi Moodle di browser tidak error di tengah jalan.
echo "[9/10] Setting PHP max_input_vars..."
sed -i 's/;max_input_vars = 1000/max_input_vars = 5000/' /etc/php/*/apache2/php.ini

# 10. Restart & Test
systemctl restart apache2
nslookup bintangukk.com
