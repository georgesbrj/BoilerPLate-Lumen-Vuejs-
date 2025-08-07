FROM composer:2.7 as builder

WORKDIR /app

COPY composer.json composer.lock ./

RUN composer install --ignore-platform-reqs --no-scripts --no-autoloader

COPY . .

RUN composer dump-autoload --optimize

FROM php:8.2-fpm-alpine

WORKDIR /var/www/html

RUN apk add --no-cache \
    libzip-dev \
    zip \
    && docker-php-ext-install pdo_mysql zip

COPY --from=builder /app .

RUN chown -R www-data:www-data /var/www/html/storage

EXPOSE 8000

CMD ["php", "-S", "0.0.0.0:8000", "-t", "public"]