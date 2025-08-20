FROM php:8.2-fpm

RUN apt-get update -y && apt-get install -y openssl unzip git curl zip libpng-dev libonig-dev libxml2-dev sqlite3 libsqlite3-dev && docker-php-ext-install pdo_sqlite mbstring exif gd

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

WORKDIR /backend

COPY . /backend

RUN composer install

EXPOSE 8081

CMD ["php", "artisan", "serve", "--host=0.0.0.0", "--port=8081"]
