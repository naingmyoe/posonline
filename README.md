၂။ လိုအပ်သော Software များ Install လုပ်ပါ
```
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx postgresql postgresql-contrib nodejs npm ufw
sudo npm install -g pm2
```
Firewall ဖွင့်ပေးပါ (80, 443, 22) -
```
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```
```
npm install
```
PostgreSQL Database ဖန်တီးပါ -
```
sudo -u postgres psql -c "CREATE DATABASE un_pos_db;"
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'YOUR_STRONG_PASSWORD';"
```
.env ဖိုင်ထဲတွင် ထည့်ပါ -
Env
```
PORT=8081
DATABASE_URL=postgres://postgres:YOUR_STRONG_PASSWORD@127.0.0.1:5432/un_pos_db
```
PM2 ဖြင့် Backend Server ကို Run ထားပါ -
```
pm2 start server.js --name "unpos"
pm2 save
pm2 startup
```
၄။ Nginx Virtual Host Config ရေးပါ (Domain ၃ ခုလုံး + SSL Challenge အတွက်)
```
sudo nano /etc/nginx/sites-available/unmobileposmm.top
```
အောက်ပါ Config ကို ကူးထည့်သိမ်းပါ -
Nginx
```
server {
    listen 80;
    server_name unmobileposmm.top www.unmobileposmm.top;

    root /var/www/unposweb/dist;
    index index.html;

    client_max_body_size 64M;

    location ~ ^/admin(\.html)?$ {
        return 404;
    }

    location ^~ /api/ {
        proxy_pass http://127.0.0.1:8081;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_read_timeout 120s;
        proxy_send_timeout 120s;
    }

    location ^~ /uploads/ {
        proxy_pass http://127.0.0.1:8081;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_read_timeout 120s;
        proxy_send_timeout 120s;
    }

    # Dev mode Service Worker အဟောင်း (dev-sw.js) ရှိနေတဲ့ Browser တွေကို Auto Unregister လုပ်ပေးရန်
    location = /dev-sw.js {
        default_type application/javascript;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        return 200 "self.addEventListener('install',()=>self.skipWaiting());self.addEventListener('activate',async()=>{const k=await caches.keys();await Promise.all(k.map(x=>caches.delete(x)));await self.registration.unregister();const c=await self.clients.matchAll({type:'window'});c.forEach(w=>w.navigate(w.url));});";
    }

    # Production Service Worker နဲ့ Manifest ကို Cache မလုပ်ရန်
    location ~* ^/(sw\.js|workbox-.*\.js|manifest\.webmanifest)$ {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        try_files $uri =404;
    }

    location ~* \.(?:js|mjs|css|png|jpg|jpeg|gif|svg|ico|webp|woff|woff2|ttf|map|webmanifest)$ {
        expires 7d;
        add_header Cache-Control "public, max-age=604800";
        try_files $uri =404;
    }

    location / {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        try_files $uri $uri/ /index.html;
    }
}


# 2. Backend API Server (https://api.unmobileposmm.top)
server {
    listen 80;
    listen [::]:80;
    server_name api.unmobileposmm.top;

    client_max_body_size 64M;

    location ^~ /.well-known/acme-challenge/ {
        allow all;
        root /var/www/unpos;
    }

    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_read_timeout 120s;
        proxy_send_timeout 120s;
    }
}

# 3. Web Admin Panel (https://admin.unmobileposmm.top)
server {
    listen 80;
    listen [::]:80;
    server_name admin.unmobileposmm.top;

    client_max_body_size 64M;

    location ^~ /.well-known/acme-challenge/ {
        allow all;
        root /var/www/unpos;
    }

    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
    }
}
```
Nginx Config ကို Enable လုပ်ပြီး Reload လုပ်ပါ -
```
sudo ln -sf /etc/nginx/sites-available/unmobileposmm.top /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```
၅။ Let's Encrypt SSL (HTTPS) တပ်ဆင်ပါ
```
sudo certbot --nginx -d unmobileposmm.top -d www.unmobileposmm.top -d api.unmobileposmm.top -d admin.unmobileposmm.top
```
(မေးလာလျှင် Email ထည့်ပါ၊ Terms Y ပေးပါ၊ Redirect HTTPS 2 ကို ရွေးပါ။)
SSL Auto-Renew စစ်ဆေးပါ -
```
sudo certbot renew --dry-run
```
