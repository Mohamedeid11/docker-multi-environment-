FROM php:8.1-apache

RUN apt-get update && apt-get install -y \
    git zip unzip libzip-dev libpng-dev libonig-dev \
  && docker-php-ext-install pdo_mysql mysqli mbstring exif pcntl \
  && a2enmod rewrite \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Composer 2 (recommended for PHP 8.1)
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
 && php composer-setup.php --install-dir=/usr/local/bin --filename=composer \
 && php -r "unlink('composer-setup.php');"

WORKDIR /var/www/html
