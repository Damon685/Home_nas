Perfect 👍 — here’s a **complete `Nextcloud-Docker-Setup.md`** guide tailored for **Windows users** who want to turn their **laptop into a NAS** that can be accessed by other devices on the same Wi-Fi network.

You can copy this into a file named `Nextcloud-Docker-Setup.md` and reuse it anytime.

---

````{"variant":"standard","title":"Nextcloud Docker Setup Guide for Windows (Laptop as NAS)","id":"48291"}
# 🧭 Nextcloud Docker Setup Guide for Windows (Laptop as NAS)

## 🧱 Overview
This guide will help you set up **Nextcloud** on a **Windows laptop** using **Docker** so it acts as a local **NAS server** accessible by other devices on the same Wi-Fi.

---

## ⚙️ Prerequisites
- Windows 10/11 with **Docker Desktop** installed.
- Administrator privileges.
- Internet connection.
- Basic PowerShell usage.

---

## 📁 Directory Setup
Create a working directory for your setup (example below):

```powershell
mkdir D:\work_404\nextcloud-docker
cd D:\work_404\nextcloud-docker
```

Folder structure:
```
nextcloud-docker/
├── docker-compose.yml
├── nextcloud/
├── db/
└── config/
```

---

## 🧩 Create Docker Compose File
Create a file named **`docker-compose.yml`** inside the directory with the following content:

```yaml
version: '3'

services:
  db:
    image: mariadb:10.5
    container_name: nc-db
    restart: always
    command: --transaction-isolation=READ-COMMITTED --binlog-format=ROW
    volumes:
      - ./db:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=example_root_password
      - MYSQL_PASSWORD=nextcloud
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud

  app:
    image: nextcloud:latest
    container_name: nc-app
    ports:
      - 8080:80
    links:
      - db
    volumes:
      - ./nextcloud:/var/www/html
      - ./config:/var/www/html/config
    environment:
      - MYSQL_PASSWORD=nextcloud
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_HOST=db
    restart: always
```

---

## ▶️ Start the Containers

Run:
```powershell
docker-compose up -d
```

Check running containers:
```powershell
docker ps
```

Wait a few minutes until initialization completes:
```powershell
docker logs -f nc-app
```
It should stop after showing:
```
Initializing nextcloud 32.x.x ...
```

---

## 🌐 Access Nextcloud

1. Find your laptop’s local IP:
   ```powershell
   ipconfig
   ```
   Example: `192.168.1.100`

2. On the same or another device connected to your home Wi-Fi, open:
   ```
   http://192.168.1.100:8080
   ```

3. You may see a **“Untrusted Domain”** warning — fix it below 👇

---

## 🔧 Fix “Untrusted Domain” Error

### Step 1 — Copy config file to host
```powershell
docker cp nc-app:/var/www/html/config/config.php .\
```

### Step 2 — Edit it in Notepad
Find the section:
```php
'trusted_domains' =>
array (
  0 => 'localhost',
),
```

Change it to include your IP:
```php
'trusted_domains' =>
array (
  0 => 'localhost',
  1 => '192.168.1.100', // your laptop IP
),
```

### Step 3 — Copy it back into the container
```powershell
docker cp .\config.php nc-app:/var/www/html/config/config.php
```

### Step 4 — Fix permissions
```powershell
docker exec -it nc-app bash
chown -R www-data:www-data /var/www/html/config
chmod -R 755 /var/www/html/config
exit
```

### Step 5 — Restart container
```powershell
docker restart nc-app
```

✅ Now `http://192.168.1.100:8080` will open without any warnings.

---

## ⚠️ Optional: Make Config Read-Only
If you want to prevent future write access to config (after setup):
```php
'config_is_read_only' => true,
```

Add this line at the end of `config.php`.

---

## 💾 Persistent Storage Layout
- `./nextcloud` → App data (themes, apps, logs)
- `./config` → Configuration (config.php)
- `./db` → Database files (MariaDB)

These persist even if you restart or rebuild containers.

---

## 🔄 Common Commands
| Action | Command |
|--------|----------|
| Start containers | `docker-compose up -d` |
| Stop containers | `docker-compose down` |
| Check logs | `docker logs -f nc-app` |
| Restart Nextcloud | `docker restart nc-app` |
| Backup config | `docker cp nc-app:/var/www/html/config ./backup-config` |

---

## 🌍 Access from Other Devices
Ensure all devices are on the **same Wi-Fi** and firewall allows inbound on port **8080**.

If Windows Firewall blocks it:
```powershell
netsh advfirewall firewall add rule name="Nextcloud" dir=in action=allow protocol=TCP localport=8080
```

Now you can open from any phone or PC:
```
http://192.168.1.100:8080
```

---

## 🎉 You’re Done!
Your Windows laptop now acts as a **local NAS cloud server** via **Nextcloud in Docker**.  
Access files, share documents, and manage storage across all your home devices.

---

### 🧰 Optional Enhancements
- Add SSL via **Caddy** or **NGINX Proxy Manager**.  
- Mount an external HDD to `./nextcloud/data`.  
- Auto-start containers on system boot.  
- Add user accounts from the web dashboard.

---

**Author:** Damon’s Local NAS Setup  
**Version:** 1.0  
**Tested On:** Windows 11 + Docker Desktop 4.34 + Nextcloud 32.0.1  
````

---

Would you like me to include a **section for adding SSL (HTTPS) via Caddy** or **NGINX Proxy Manager**, so you can securely access it from outside your network too?
