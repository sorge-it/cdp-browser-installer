# A minimal Ubuntu without the libraries of the pair, so that `deps` proves its list. 26.04, as the
# PHP of 24.04 is 8.3. Composer only. A Dockerfile, so Dependabot updates the digests.
FROM composer:2.11.3@sha256:7300b1d7254fa3d1db0d6b30f006f7898fc768f28db6720607cb66e59566032f AS composer

FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd

COPY --from=composer /usr/bin/composer /usr/local/bin/composer
