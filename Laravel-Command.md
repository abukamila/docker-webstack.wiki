create new project
```
docker run --rm -v "$(pwd):/app" composer/composer create-project --prefer-dist laravel/laravel src --ignore-platform-reqs --no-scripts
```

running artisan
```
docker exec -it -w /var/www/projects/YOURPROJECT/src php7.fpm php artisan 
```

