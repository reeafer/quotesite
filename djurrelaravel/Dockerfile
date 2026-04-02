FROM php:8.5-cli

RUN apt-get iupdate && apt-get install -y \
    git curl zip unzip libpq-dev nodejs npm \
    && docker-php-ext-nstall pdo pdo_pgsql

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN composer install --no-dev --optimize-autoloader

RUN npm run build

EXPOSE 8000

CMD ["sh", "-c", "php artisan migrate --force && php artisan serve --host=0.0.0.0 --port=8000"]