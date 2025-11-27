FROM php:7.4-apache

# System deps and common PHP extensions for many apps (adjust as needed)
RUN apt-get update && apt-get install -y \
    git zip unzip libzip-dev libpng-dev libonig-dev \
  && docker-php-ext-install pdo_mysql mysqli mbstring exif pcntl \
  && a2enmod rewrite \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Composer v1 compat if needed OR composer 1/2 depending on target
# Here we download Composer 1.10.22 (compatible with some legacy PHP 7.4 projects)
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
 && php composer-setup.php --version=1.10.22 --install-dir=/usr/local/bin --filename=composer \
 && php -r "unlink('composer-setup.php');"

WORKDIR /var/www/html
