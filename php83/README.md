# php-server:8.3.38-httpd2.4.72
cd php83
docker build . -t registry.gitlab.com/prochazka-dominik/docker/php-server:8.3.38-httpd2.4.72 --no-cache
docker push registry.gitlab.com/prochazka-dominik/docker/php-server:8.3.38-httpd2.4.72
