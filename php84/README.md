# php-server:8.4.27-httpd2.4.71
cd php84
docker build . -t registry.gitlab.com/prochazka-dominik/docker/php-server:8.4.27-httpd2.4.71 --no-cache
docker push registry.gitlab.com/prochazka-dominik/docker/php-server:8.4.27-httpd2.4.71
