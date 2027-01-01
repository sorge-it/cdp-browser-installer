# The suite on musl with the lowest PHP: unzip for Info-ZIP, zip for the fixtures of the tests,
# pcntl for the tests of a signal. A Dockerfile, so Dependabot updates the digests.
FROM composer:2.11.3@sha256:7300b1d7254fa3d1db0d6b30f006f7898fc768f28db6720607cb66e59566032f AS composer

FROM php:8.4.28-cli-alpine@sha256:4e42069d2fb29484aa2a5625125a801647f96d7ea060852a17e4218d96f34803

COPY --from=composer /usr/bin/composer /usr/local/bin/composer

RUN apk add --no-cache unzip libzip-dev $PHPIZE_DEPS linux-headers > /dev/null \
    && docker-php-ext-install zip pcntl > /dev/null
