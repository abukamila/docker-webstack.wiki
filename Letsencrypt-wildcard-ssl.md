 docker run --rm --name temp_certbot \
    -v /root/docker-webstack/certbot/conf:/etc/letsencrypt \
    -v /root/docker-webstack/certbot/www:/tmp/letsencrypt \
    -v /root/docker-webstack/certbot/log:/var/log \
    -v /root/docker-webstack/cloudflare.ini:/var/cloudflare.ini \
    certbot/dns-cloudflare certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials /var/cloudflare.ini \
  -d *.katsini.com

---

cloudflare.ini
-
```
dns_cloudflare_email = email@example.com
dns_cloudflare_api_key = "CLOUDFLARE_API_KEY"
```