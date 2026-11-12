# php-server:8.2.35-httpd2.4.71
cd php82
docker build . -t registry.gitlab.com/prochazka-dominik/docker/php-server:8.2.35-httpd2.4.71 --no-cache
docker push registry.gitlab.com/prochazka-dominik/docker/php-server:8.2.35-httpd2.4.71
