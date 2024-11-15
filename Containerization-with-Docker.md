
`# Chọn base image
FROM php:7.4-apache

# Cài đặt các dependencies và PHP extensions
RUN apt-get update && apt-get install -y \
    libpng-dev libjpeg-dev libfreetype6-dev && \
    docker-php-ext-configure gd --with-freetype --with-jpeg && \
    docker-php-ext-install gd mysqli pdo pdo_mysql

# Sao chép mã nguồn từ thư mục hiện tại vào trong container
COPY ./data /var/www/html

# Cấp quyền cho các thư mục và file
RUN chown -R www-data:www-data /var/www/html && \
    chmod -R 755 /var/www/html

# Mở port 80 để có thể truy cập từ bên ngoài
EXPOSE 80
`