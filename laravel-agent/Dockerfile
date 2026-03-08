# Dockerfile
FROM jenkins/ssh-agent:latest
# install dependencies for laravel
RUN apt update && apt install php8.2 -y
RUN apt install -y php-xml php-mbstring php-curl npm
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
RUN php composer-setup.php
RUN php -r "unlink('composer-setup.php');"
RUN mv composer.phar /usr/local/bin/composer
RUN apt install php-fileinfo php-zip -y