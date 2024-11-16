### Comprehensive Guide: Deploying a Staging Site Using Docker
This guide outlines the process to create a staging site from a live WordPress site using Docker. The staging site will reside on the same server as the live site, and this document assumes a typical WordPress folder structure. Adjustments are noted where required.

***
## Overview
### Purpose
* Simplify migration and duplication processes.
* Provide a controlled environment to test updates or changes before applying them to the live site.

### Assumptions
* Live site is located in `/var/www/html/`.
* Staging site will be located in `/var/www/staging/`.
* Live and staging site databases use **MariaDB**.
* The server environment is Linux-based.

***

## Preparation
### Step 1: Gather Server Information
Ensure you have the following information about the live site:
* ![image](https://github.com/user-attachments/assets/b8ef0082-fd51-44d8-a8fe-17c5e419d1d6)

### Step 2: Ensure Docker and Docker Compose Are Installed
Run the following commands on your server:
* `sudo apt update`
* `sudo apt install -y docker.io docker-compose`
* `docker --version`
* `docker-compose --version`

***
## Implementation
### Step 3: Set Up the Staging Site Folder
1. Create the folder for the staging site:
* `mkdir -p /var/www/staging/html`

2. Copy files from the live site:
* `rsync -avz --partial --compress /var/www/html/ /var/www/staging/html/`

3. Confirm that the files are successfully copied:
* `ls -l /var/www/staging/html/`

***
### Step 4: Create Docker Files
1. **Create** Dockerfile
Navigate to the staging directory and create the Dockerfile:
* `cd /var/www/staging/`
* `nano Dockerfile`

Add the following content:
<pre>
FROM php:7.4-apache

# Install necessary PHP extensions
RUN apt-get update && apt-get install -y \
    libpng-dev libjpeg-dev libfreetype6-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install gd mysqli

# Copy WordPress files
COPY html/ /var/www/html/

# Set permissions
RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 755 /var/www/html

# Enable Apache rewrite module
RUN a2enmod rewrite
</pre>

Save and exit: `Ctrl + O, Enter, Ctrl + X.`

2. **Create** `docker-compose.yml`
Create the `docker-compose.yml` file: 
* `nano docker-compose.yml`

Add the following content:
<pre>
version: '3.8'

services:
  wordpress:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    volumes:
      - ./html:/var/www/html
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: ${DB_USER}
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
      WORDPRESS_DB_NAME: ${DB_NAME}

  db:
    image: mariadb:10.3
    container_name: staging_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
</pre>

Save and exit: `Ctrl + O, Enter, Ctrl + X.`

***
### Step 5: Secure Sensitive Information
1. Create a `.env` file in the staging directory:
* `nano .env`
Add the following variables:
<pre>
DB_ROOT_PASSWORD=root_password
DB_NAME=staging_db
DB_USER=staging_user
DB_PASSWORD=staging_password
</pre>
2. Update `.gitignore` to exclude `.env`:
`echo ".env" >> .gitignore`

***
### Step 6: Handle the Database
**1. Export Live Site Database**
Run the following command to export the database:
* `mysqldump -u live_user -p live_db > /var/www/staging/live_db.sql`

**2. Import Database into the Staging Environment**
After starting the containers (Step 6), import the database:
* `docker exec -i staging_db mysql -u staging_user -p staging_db < /var/www/staging/live_db.sql`

***

### Step 7: Start the Staging Site
**1. Build and Start Containers**
From the staging directory:
* `cd /var/www/staging/`
* `docker-compose up -d --build`

**2. Verify Containers Are Running**
Check the status:
* `docker ps`

***

### Step 8: Update WordPress Configuration
1. **Edit** `wp-config.php`
Open the `wp-config.php` file in the staging directory:
* `nano /var/www/staging/html/wp-config.php`

Update the database connection details:
<pre>
define('DB_NAME', 'staging_db');
define('DB_USER', 'staging_user');
define('DB_PASSWORD', 'staging_password');
define('DB_HOST', 'db');
</pre>
**2. Save and Exit**
Save changes: Ctrl + O, Enter, Ctrl + X.

***

### Step 9: Access the Staging Site

1. Open your browser and navigate to:
* `http://<your-server-ip>:8080`

2. Log in to WordPress Admin:
* `http://<your-server-ip>:8080/wp-admin`

***
### Step 10: Reverse Proxy with Nginx and HTTPS Configuration
Refer to the guide: [https://github.com/codteam1608/documentation/wiki/Reverse-Proxy-with-Nginx-and-HTTPS-Configuration](https://github.com/codteam1608/documentation/wiki/Reverse-Proxy-with-Nginx-and-HTTPS-Configuration)
***

## Key Notes for Clients
1. Replace placeholders in the guide:
* `<your-server-ip>`: Your server’s IP address.
* `live_user, live_db, etc.`: Actual live site credentials.
* `staging_user, staging_db, etc.`: New staging credentials.

2. Files Created:

* `Dockerfile` and `docker-compose.yml` are located in `/var/www/staging/`.

3. Staging site is accessible only through the specified port (e.g., 8080).

***

### Additional Steps (Optional)
Configure a domain (e.g., `staging.example.com`) with a reverse proxy for easier access.
Automate updates between live and staging with a cron job for `rsync`.
This guide is tailored for WordPress and can be extended to other applications.

***

### Troubleshooting Docker, Nginx, and SSL Configuration Errors
* **1. Docker Errors:**
When to Encounter: When containers fail to start or encounter errors while running.
How to Use: Use docker ps to check container status, and docker logs `<container_id>` to view detailed logs.
* **2. Nginx Configuration Errors:**
When to Encounter: When Nginx fails to start or does not function as expected after configuration.
How to Use: Run `sudo nginx -t` to check configuration syntax, and `sudo systemctl restart nginx` to restart Nginx.
* **3. Certbot SSL Errors:**
When to Encounter: When SSL certificates fail to renew or when issues occur during installation.
How to Use: Use `sudo certbot renew --dry-run` to check the ability to renew certificates.


***

## **About the Author**

This page is proudly crafted by **CODTeam** – a team of passionate developers dedicated to creating innovative and user-centric solutions. With expertise in WordPress, Docker, and modern web technologies, we aim to empower businesses with seamless digital experiences.

---

### **Why Choose CODTeam?**
- 🔧 Expert in custom development and integrations.
- 🚀 Focus on performance and scalability.
- 🌐 Dedicated support to bring your ideas to life.

---

Stay connected with **CODTeam**:
- 🌍 Website: [www.codteam.com](https://www.codteam.com)
- ✉️ Email: [codteam1608@gmail.com](mailto:codteam1608@gmail.com)
Let’s build something amazing together!

