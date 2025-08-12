# 🌐 Website & WordPress Setup — Manual & Automated (IAC with Vagrant)

## 📌 Overview

This repository contains **two implementations** of setting up a Website and WordPress:

1. **Manual Setup** — Step-by-step Linux server configuration and deployment.
2. **Automated Setup (IAC)** — Using **Vagrant** with provisioning scripts to automate the deployment.

This project showcases:

- **Linux server administration**
- **Apache & MySQL setup**
- **PHP configuration**
- **Vagrant automation**
- **Provisioning with shell scripts**
- **Infrastructure as Code (IAC)** principles

---

## 🛠 Technologies Used

- **Linux** (CentOS / Ubuntu)
- **Apache HTTP Server**
- **MySQL / MariaDB**
- **PHP**
- **Vagrant**
- **Shell Scripting**

---

## 📜 Manual Website Setup Commands

**Environment:** CentOS 7 / 8

```bash
# 1️⃣ Update packages
sudo yum update -y

# 2️⃣ Install Apache
sudo yum install httpd wget unzip vim -y

# 3️⃣ Start and enable Apache
sudo systemctl start httpd
sudo systemctl enable httpd

# 4️⃣ Allow HTTP traffic in firewall
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# 5️⃣ Download HTML template
wget https://www.tooplate.com/zip-templates/2098_health.zip

# 6️⃣ Extract and move files to web root
unzip 2098_health.zip
sudo mv 2098_health/* /var/www/html/

# 7️⃣ Restart Apache
sudo systemctl restart httpd

# 8️⃣ Access site in browser
http://<server-ip>
```

---

## 📜 Manual WordPress Setup Commands

**Environment:** Ubuntu 20.04

#### 1. Install Dependencies

```bash
sudo apt update

sudo apt install -y apache2 \
                    ghostscript \
                    libapache2-mod-php \
                    mysql-server \
                    php \
                    php-bcmath \
                    php-curl \
                    php-imagick \
                    php-intl \
                    php-json \
                    php-mbstring \
                    php-mysql \
                    php-xml \
                    php-zip
```

#### 2. Install WordPress

```bash
sudo mkdir -p /srv/www
sudo chown www-data: /srv/www

# Download and extract WordPress directly into /srv/www as user www-data
curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www
```

#### 3. Apache Virtual Host for WordPress

```bash
cat << EOF | sudo tee /etc/apache2/sites-available/wordpress.conf
<VirtualHost *:80>
    DocumentRoot /srv/www/wordpress
    <Directory /srv/www/wordpress>
        Options FollowSymLinks
        AllowOverride All
        DirectoryIndex index.php
        Require all granted
    </Directory>
    <Directory /srv/www/wordpress/wp-content>
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
EOF
```

#### 4. Configure Apache for WordPress

```bash
sudo a2ensite wordpress
sudo a2enmod rewrite
sudo a2dissite 000-default
sudo systemctl reload apache2
```

#### 5. Configure MySQL Database

```bash
sudo mysql -u root -e "CREATE DATABASE wordpress;"
sudo mysql -u root -e "CREATE USER 'wordpress'@'localhost' IDENTIFIED BY '<secure-password>';"
sudo mysql -u root -e "GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER ON wordpress.* TO 'wordpress'@'localhost';"
sudo mysql -u root -e "FLUSH PRIVILEGES;"
```

#### 6. Configure WordPress to Connect to Database

```bash
sudo -u www-data cp /srv/www/wordpress/wp-config-sample.php /srv/www/wordpress/wp-config.php

sudo -u www-data sed -i "s/database_name_here/wordpress/" /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i "s/username_here/wordpress/" /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i "s/password_here/<secure-password>/" /srv/www/wordpress/wp-config.php
```

#### 7. Set WordPress Security Keys

Generate new keys at [WordPress.org secret-key service](https://api.wordpress.org/secret-key/1.1/salt/) and append them to `wp-config.php`:

```bash
cat << 'EOF' | sudo tee -a /srv/www/wordpress/wp-config.php

define('AUTH_KEY',         'oR%PotIDyIAphj/W~^J@Y%<.TEMh6a8szJ+Z$aY,jK^^W^.,_u&;FN~X29iICT+=');
define('SECURE_AUTH_KEY',  'lu7k/ZmON-&r6bN@`4dI.t,<<e9I|yv`hb^NDDF+&ND4.g-yGq_I}7q=q.AsBL,O');
define('LOGGED_IN_KEY',    'Xjn<*uA/6F17qdhsxR6h@ m>(25C~41muLd4AyBOAi%IWIwqS+QcyL!fN$aP$4T<');
define('NONCE_KEY',        'G;H.Juw=E^<y(&m6n/s.n`si6;<V1,=iQpE_Jut}aeqtf$R8%vFdr[o93iXtUpTX');
define('AUTH_SALT',        'w1OHz|If:!KZt+@>!MDe-}Z$|*M>Ar9@ OffxS?n#29D^+U.G=WhY~/K$h!YVg*,');
define('SECURE_AUTH_SALT', '0O~*Y>L,d4Y0D3I=0ln_2gij+TdAO--c-z|oL0%jsl>x<S[OqD$QpfA7l9x`0l1D');
define('LOGGED_IN_SALT',   '+LYxWL2cMVvV$vYtEMEku3K);b=^f/EEBi]&8vh9S3o@T2mw}Doe Q7T_qJaNpf}');
define('NONCE_SALT',       '1 ^?bqvEeTsrl.;%w0p`tv=+_|/H?4J@R=N. ;;jRM6z^et!f+{6^mxdvy;VO;S|');

EOF
```

#### 8. Restart Services

```bash
sudo systemctl restart mysql
sudo systemctl restart apache2
```

#### 9. Access WordPress Setup

Open your browser and go to:  
`http://<server-ip>`

---

## 📄 Official Documentation

For a detailed guide on installing and configuring WordPress, you can also follow the official Ubuntu tutorial:  
🔗 [Install and Configure WordPress — Ubuntu.com](https://ubuntu.com/tutorials/install-and-configure-wordpress)

---

## ⚡ Automated Setup (IAC)

Using **Vagrant**:

- Define VM specs in `Vagrantfile`
- Provision using a `.sh` script to:
  - Install Apache, MySQL, PHP
  - Deploy website or WordPress automatically
  - Configure permissions & firewall

```bash
# Run Automated Setup
vagrant up
```

---

## 📌 Learning Outcomes

- Hands-on experience in manual server configuration
- Understanding Linux package management
- Setting up Apache web server & MySQL
- Deploying applications both manually & using Infrastructure as Code
- Writing reusable provisioning scripts
