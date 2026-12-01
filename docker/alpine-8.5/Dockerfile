# The suite on musl with the newest PHP, and the container of the workflow works-with. sockets for
# chrome-php/chrome there, the rest as in alpine-8.4. A Dockerfile, so Dependabot updates the digests.
FROM composer:2.11.1@sha256:8de2184c6de224f4689e8f80ed5f5edaf0030b6b8b7839a22a2bcb6722ac87d0 AS composer

FROM php:8.5.12-cli-alpine@sha256:1ff5b45922ab30f418447c6089dbe2eba5f01e0b2742863d0327ac349305d70f

COPY --from=composer /usr/bin/composer /usr/local/bin/composer

RUN apk add --no-cache unzip libzip-dev $PHPIZE_DEPS linux-headers > /dev/null \
    && docker-php-ext-install zip pcntl sockets > /dev/null
