# syntax=docker/dockerfile:1

# Imágenes oficiales fijadas por versión y huella.
FROM node:22.22-trixie-slim@sha256:8cd0ffd483b64585c6d135364bea5f937ff40cd3da431789af011f9ee8d55af0 AS node-build
FROM composer:2.11.4@sha256:e9b7acaf51666397cca0df2e570b7e1bf01a3bb8154737244025b6e215baaa0e AS composer-build

FROM php:8.4.29-apache-trixie@sha256:1811802e779f3f1926156ff8d1b299437cc161cd8272c2db0144bb79273fcff9 AS php-base

# Extensiones PHP necesarias para OSPOS y para instalar sus dependencias.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libfreetype-dev \
        libgd-dev \
        libicu-dev \
        libjpeg-dev \
        libpng-dev \
        libwebp-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install -j"$(nproc)" bcmath gd intl mysqli \
    && a2enmod rewrite \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# La compilación falla si la imagen base deja de cumplir docs/INSTALL.md.
RUN php -r ' \
    if (version_compare(PHP_VERSION, "8.4.28", "<") || version_compare(PHP_VERSION, "8.5.0", ">=")) { \
        fwrite(STDERR, "Unsupported PHP version: " . PHP_VERSION . PHP_EOL); \
        exit(1); \
    } \
    $required = ["bcmath", "curl", "gd", "intl", "json", "mbstring", "mysqli", "openssl", "xml"]; \
    foreach ($required as $extension) { \
        if (!extension_loaded($extension)) { \
            fwrite(STDERR, "Missing PHP extension: " . $extension . PHP_EOL); \
            exit(1); \
        } \
    } \
    echo "PHP " . PHP_VERSION . " and required extensions: OK" . PHP_EOL; \
'

# Etapa de compilación: aquí sí existen Composer, Node, npm y herramientas.
FROM php-base AS builder

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git unzip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer-build /usr/bin/composer /usr/local/bin/composer
COPY --from=node-build /usr/local/bin/node /usr/local/bin/node
COPY --from=node-build /usr/local/lib/node_modules /usr/local/lib/node_modules

RUN ln -sf ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -sf ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

WORKDIR /app
ENV COMPOSER_ALLOW_SUPERUSER=1

# Solo entra al constructor el código y los archivos necesarios.
COPY composer.json composer.lock package.json package-lock.json gulpfile.js LICENSE ./
COPY app/ ./app/
COPY public/ ./public/
COPY resources/ ./resources/
COPY spark preload.php ./

RUN composer install --no-dev --no-interaction --no-progress --prefer-dist --optimize-autoloader \
    && composer check-platform-reqs --lock --no-dev \
    && npm ci --no-audit --no-fund \
    && npm run build

# Imagen final: sin Node, npm, Composer, pruebas ni código de desarrollo.
FROM php-base AS runtime

ARG OSPOS_REVISION=unknown

LABEL org.opencontainers.image.title="Kubo OSPOS (fork no oficial de OpenSourcePOS)" \
      org.opencontainers.image.description="Punto de venta local basado en Open Source Point of Sale" \
      org.opencontainers.image.source="https://github.com/kubeekapoor/kubo-ospos" \
      org.opencontainers.image.version="3.4.4" \
      org.opencontainers.image.revision="${OSPOS_REVISION}" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.authors="Kubo OSPOS; proyecto original: jekkos, objecttothis y colaboradores de OpenSourcePOS" \
      org.opensourcepos.upstream="https://github.com/opensourcepos/opensourcepos"

WORKDIR /app

COPY --from=builder /app/app ./app
COPY --from=builder /app/public ./public
COPY --from=builder /app/resources ./resources
COPY --from=builder /app/vendor ./vendor
COPY --from=builder /app/composer.json /app/composer.lock ./
COPY --from=builder /app/spark /app/preload.php /app/LICENSE ./

RUN mkdir -p \
        /app/writable/logs \
        /app/writable/cache \
        /app/writable/session \
        /app/writable/uploads \
        /app/writable/backup \
        /app/writable/debugbar \
        /app/public/uploads/item_pics

COPY .env.example ./
COPY writable/uploads/importCustomers.csv ./writable/uploads/importCustomers.csv
COPY kubo/php.ini /usr/local/etc/php/conf.d/zz-kubo.ini

RUN chown -R root:www-data /app \
    && chmod -R go-w,o= /app \
    && chown -R www-data:www-data /app/writable /app/public/uploads \
    && chmod 750 \
        /app/writable/logs \
        /app/writable/uploads \
        /app/writable/cache \
        /app/writable/session \
        /app/writable/backup \
        /app/writable/debugbar \
        /app/public/uploads \
        /app/public/uploads/item_pics \
    && chmod 640 /app/writable/uploads/importCustomers.csv \
    && rm -rf /var/www/html \
    && ln -nsf /app/public /var/www/html

EXPOSE 80
CMD ["apache2-foreground"]
