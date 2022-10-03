```
sudo apt-get update

sudo sh -c "echo -n 'myuser:' >> /etc/nginx/.htpasswd"
sudo sh -c "openssl passwd -apr1 >> /etc/nginx/.htpasswd"
```

### Semak 
```
cat /etc/nginx/.htpasswd
```

## implementation.
masukkan code di bawah 
```
# /etc/nginx/site-enabled/default
location / {
 # ...

 auth_basic "Restricted Content";
 auth_basic_user_file /etc/nginx/.htpasswd;
 }
```

## Restart nginx
```
service nginx restart
```