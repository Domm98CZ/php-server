# php-server:8.2.37-httpd2.4.72
cd php82
docker build . -t registry.gitlab.com/prochazka-dominik/docker/php-server:8.2.37-httpd2.4.72 --no-cache
docker push registry.gitlab.com/prochazka-dominik/docker/php-server:8.2.37-httpd2.4.72
