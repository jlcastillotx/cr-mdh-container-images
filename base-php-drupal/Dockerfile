# Imagen base de Drupal/PHP (pipeline 1 -> ECR "base-php-drupal").
# La imagen de Drupal la usa con: ARG BASE_IMAGE / FROM ${BASE_IMAGE}
# PHP 8.3 + Apache, con las extensiones que exige Drupal 10/11 y las de s3fs y Search API.
# Base de datos: RDS for PostgreSQL (pdo_pgsql; Drupal usa el driver "pgsql").
FROM public.ecr.aws/docker/library/php:8.3-apache-bookworm

# Parches de seguridad del sistema base (el escaneo de ECR bloquea hallazgos CRITICAL).
RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        libfreetype6-dev libjpeg62-turbo-dev libpng-dev libwebp-dev \
        libzip-dev libicu-dev libonig-dev libpq-dev unzip git curl postgresql-client \
    && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install -j"$(nproc)" gd pdo_pgsql opcache zip intl mbstring bcmath exif \
    && apt-get purge -y --auto-remove libfreetype6-dev libjpeg62-turbo-dev libpng-dev libwebp-dev libzip-dev libicu-dev libonig-dev libpq-dev \
    && apt-get install -y --no-install-recommends libfreetype6 libjpeg62-turbo libpng16-16 libwebp7 libzip4 libicu72 libonig5 libpq5 \
    && apt-get purge -y --auto-remove linux-libc-dev \
    && rm -rf /var/lib/apt/lists/*
# linux-libc-dev (cabeceras del kernel, solo para compilar) se quita: Inspector reporta en él los CVE del kernel
# aunque el contenedor nunca usa ese kernel (Fargate usa el suyo).

# Composer (para instalar Drupal en la imagen de aplicación).
COPY --from=public.ecr.aws/docker/library/composer:2 /usr/bin/composer /usr/local/bin/composer

# Ajustes de PHP para producción.
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" \
    && { \
        echo 'memory_limit=512M'; \
        echo 'upload_max_filesize=64M'; \
        echo 'post_max_size=64M'; \
        echo 'expose_php=Off'; \
        echo 'opcache.memory_consumption=192'; \
        echo 'opcache.max_accelerated_files=20000'; \
        echo 'opcache.validate_timestamps=0'; \
    } > "$PHP_INI_DIR/conf.d/zz-portal.ini"

# Apache: docroot en web/ (estructura de drupal/recommended-project), mod_rewrite y sin firma del servidor.
ENV APACHE_DOCUMENT_ROOT=/var/www/html/web
RUN sed -ri 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf \
    && sed -ri 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf \
    && a2enmod rewrite headers remoteip \
    && { \
        echo 'ServerTokens Prod'; \
        echo 'ServerSignature Off'; \
        echo '<Directory ${APACHE_DOCUMENT_ROOT}>'; \
        echo '  AllowOverride All'; \
        echo '</Directory>'; \
        echo 'RemoteIPHeader X-Forwarded-For'; \
    } > /etc/apache2/conf-enabled/zz-portal.conf

WORKDIR /var/www/html
EXPOSE 80
