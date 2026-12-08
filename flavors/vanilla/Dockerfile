ARG PHP_VERSION=8.2
ARG BUILD_ARCH="amd64"
ARG BUILD_FLAVOR=""
FROM fbraz3/php-fpm:$PHP_VERSION$BUILD_FLAVOR
USER root

ARG PHP_VERSION
ARG BUILD_ARCH
ENV DEBIAN_FRONTEND=noninteractive
ENV ENTRYPOINT_COMMAND="/usr/bin/tail -f /var/log/apache2/access.log"

COPY ../../assets/scripts/docker-entrypoint.sh /entrypoints/2-apache2-entrypoint.sh
COPY ../../assets/scripts/healthcheck.sh /healthcheck.sh
RUN chmod +x /entrypoints/2-apache2-entrypoint.sh /healthcheck.sh

# Ensure php repo is up-to-date, apply security updates, and install apache2
RUN set -e; \
    i=1; \
    while [ "$i" -le 10 ]; do \
      if add-apt-repository -y -n ppa:ondrej/php; then \
        break; \
      fi; \
      if [ "$i" -eq 10 ]; then \
        exit 1; \
      fi; \
      i=$((i + 1)); \
      sleep 10; \
    done; \
    i=1; \
    while [ "$i" -le 10 ]; do \
      rm -rf /var/lib/apt/lists/*; \
      if apt-get update --allow-releaseinfo-change \
           -o Acquire::Retries=5 \
           -o Acquire::http::No-Cache=true && \
         apt-get -yq dist-upgrade && \
         apt-get install -fy --no-install-recommends apache2; then \
        break; \
      fi; \
      if [ "$i" -eq 10 ]; then \
        exit 1; \
      fi; \
      i=$((i + 1)); \
      sleep 10; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY ../../assets/monit/apache2 /etc/monit/conf-enabled/
COPY ../../assets/apache2/000-default.conf /etc/apache2/sites-enabled/000-default.conf

RUN a2enmod rewrite; \
    a2enmod proxy; \
    a2enmod proxy_fcgi

RUN mkdir /etc/apache2/custom-conf/; \
    touch /etc/apache2/custom-conf/dummy.conf;

# Disable OPcache JIT buffer allocation when JIT is off (avoids PHP 8.4 arm64 PIE/mmap collisions)
RUN set -e; \
    if [ -f "/etc/php/$PHP_VERSION/mods-available/opcache.ini" ] && \
       grep -q '^opcache\.jit=off' "/etc/php/$PHP_VERSION/mods-available/opcache.ini" && \
       ! grep -q '^opcache\.jit_buffer_size=' "/etc/php/$PHP_VERSION/mods-available/opcache.ini"; then \
        echo "opcache.jit_buffer_size=0" >> "/etc/php/$PHP_VERSION/mods-available/opcache.ini"; \
    fi

# Fix Permissions
RUN chown -R www-data. /var/log/apache2; \
    chown -R www-data. /var/lib/apache2; \
    chown -R www-data. /etc/apache2/custom-conf/; \
    chown -R www-data. /etc/apache2/sites-enabled/; \
    chown -R www-data. /etc/apache2/sites-available/; \
    rm -rf /var/run/apache2/apache2.pid; \
    chown www-data. /var/run/apache2/; \
    chown -R www-data. /var/run/php/ /run/php/ /var/log/php* /etc/php/$PHP_VERSION/fpm/ 2>/dev/null || true;

WORKDIR /app
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 CMD /healthcheck.sh
USER www-data
ENTRYPOINT ["/docker-entrypoint.sh"]
