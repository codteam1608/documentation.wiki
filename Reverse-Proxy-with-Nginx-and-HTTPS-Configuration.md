### Assumptions / Customizable Values
Before starting, please modify the following values to match your environment:

1. Domain Name: Replace `staging.example.com` with your actual domain (e.g., `staging.yourdomain.com`).
2. SSL Certificate Paths: Certbot will configure these automatically, but note the paths:
* Certificate: `/etc/letsencrypt/live/staging.example.com/fullchain.pem`
* Key: `/etc/letsencrypt/live/staging.example.com/privkey.pem`
3. Proxy Pass: Update proxy_pass `http://127.0.0.1:8080`; with your container's internal address and port.
4. Certbot Email: Provide your email for renewal notifications during Certbot setup.
5. Database Credentials: Ensure the correct database name, user, and password in configuration files.
6. Nginx Configuration File: The Nginx configuration file location `/etc/nginx/sites-available/staging.conf` is a typical setup. If you use a different directory structure or file name, adjust accordingly.
7. Port Configuration: Default port for the staging site is `8080`. Update if your setup uses a different port.


***

## 1. Install Certbot to Obtain an SSL Certificate from Let's Encrypt
Certbot is the official tool provided by Let's Encrypt to easily obtain and manage SSL certificates.

### Step 1: Install Certbot and the Nginx Plugin
To install Certbot and its Nginx plugin, run the following commands on your server:
<pre>
sudo apt update
sudo apt install certbot python3-certbot-nginx
</pre>

## 2. Configure Nginx for HTTPS
Before using Certbot, you need to configure Nginx to handle HTTP and HTTPS traffic.

### Step 2: Create or Edit the Nginx Configuration for Staging Site
Edit the Nginx configuration file for your staging site or create a new one:
<pre>
sudo nano /etc/nginx/sites-available/staging.conf
</pre>
Add the following content to handle HTTP and HTTPS traffic:
<pre>
# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name staging.example.com;  # Replace with your domain name

    # Redirect all HTTP traffic to HTTPS
    return 301 https://$host$request_uri;
}

# Configure SSL for HTTPS
server {
    listen 443 ssl;
    server_name staging.example.com;  # Replace with your domain name

    ssl_certificate /etc/letsencrypt/live/staging.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/staging.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers on;

    location / {
        proxy_pass http://127.0.0.1:8080;  # Replace with your container's internal address
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
</pre>

### Step 3: Enable the Nginx Site
Create a symbolic link to enable the configuration:
<pre>
sudo ln -s /etc/nginx/sites-available/staging.conf /etc/nginx/sites-enabled/
</pre>

## 3. Obtain an SSL Certificate from Let's Encrypt
### Step 4: Use Certbot to Automatically Configure SSL
Run Certbot to obtain an SSL certificate for your domain:
<pre>
sudo certbot --nginx -d staging.example.com
</pre>
Certbot will automatically obtain the SSL certificate, configure Nginx, and set up the necessary SSL settings.

## 4. Test and Reload Nginx
### Step 5: Check the Nginx Configuration
To ensure there are no syntax errors, run:
<pre>
sudo nginx -t
</pre>

### Step 6: Reload Nginx
Reload Nginx to apply the changes:
<pre>
sudo systemctl reload nginx
</pre>

## 5. Test the HTTPS Configuration
Open a browser and navigate to your staging site using HTTPS:
<pre>
https:_//staging.example.com_
</pre>
If everything is configured correctly, you should see a lock icon in the browser's address bar, indicating that the connection is secured via HTTPS.

## 6. Auto-Renew SSL Certificate
Let's Encrypt certificates are valid for 90 days, so you need to ensure that the certificates are automatically renewed.

### Step 7: Set Up Automatic Renewal
Certbot automatically sets up a cron job for certificate renewal. However, to verify or manually configure it, edit the cron jobs:
<pre>
sudo crontab -e
</pre>
Add the following line to renew the SSL certificate twice a day:
<pre>
0 0,12 * * * certbot renew --quiet && systemctl reload nginx
</pre>
## 7. Summary

1. HTTP to HTTPS Redirect: All HTTP traffic will be redirected to HTTPS for secure communication.
2. SSL Configuration: Certbot handles obtaining and installing the SSL certificate from Let's Encrypt, configuring Nginx to support HTTPS.
3. Automatic Renewal: SSL certificates are automatically renewed using Certbot, ensuring the certificate is always valid.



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
