FROM composer:2 AS composer

FROM php:8.5-cli-trixie

RUN printf '%s\n' \
        'unset HISTFILE' \
        "alias pd='pushd . > /dev/null'" \
        "PS1='\[\e[01;91m\]\u@\h \[\e[01;94m\]\w>\[\e[0;37m\]'" >> /root/.bashrc
COPY --chown=root:root mc /root/.config/mc/

RUN apt-get update \
    && apt-get install -y --no-install-recommends ffmpeg iputils-ping unzip mc \
    aptitude net-tools iproute2 bind9-host gnupg curl ca-certificates zip \
    && docker-php-ext-install -j"$(nproc)" pcntl pdo_mysql sockets \
    && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    xdebug_dir="$(mktemp -d)"; \
    curl -fsSL --retry 3 https://xdebug.org/files/xdebug-3.5.3.tgz -o "$xdebug_dir/xdebug.tgz"; \
    tar -xzf "$xdebug_dir/xdebug.tgz" -C "$xdebug_dir" --strip-components=1; \
    (cd "$xdebug_dir" && phpize && ./configure --enable-xdebug && make -j"$(nproc)" && make install); \
    rm -rf "$xdebug_dir"; \
    docker-php-ext-enable xdebug; \
    printf '%s\n' \
        'xdebug.client_host = host.docker.internal' \
        'xdebug.client_port = 9003' \
        'xdebug.collect_assignments = true' \
        'xdebug.collect_params = true' \
        'xdebug.collect_return = true' \
        'xdebug.idekey = phpstorm' \
        'xdebug.mode = debug' \
        'xdebug.start_with_request = trigger' \
        'xdebug.trigger_value = phpstorm' >> "$PHP_INI_DIR/conf.d/docker-php-ext-xdebug.ini"

WORKDIR /var/www/html

ARG HOST_USER=user
ARG HOST_GROUP=user
ARG HOST_UID=1000
ARG HOST_GID=1000

ENV USER_HOME=/home/${HOST_USER}

RUN set -eux; \
    test "$HOST_UID" -gt 0; \
    test "$HOST_GID" -ge 0; \
    groupadd --gid 999 unit; \
    useradd --uid 999 --gid unit --no-create-home --home-dir /nonexistent --shell /bin/false unit; \
    existing_gid="$(getent group "$HOST_GROUP" | cut -d: -f3)"; \
    if [ "$existing_gid" != "$HOST_GID" ]; then \
        existing_group="$(getent group "$HOST_GID" | cut -d: -f1)"; \
        if [ -n "$existing_gid" ]; then \
            groupmod --gid "$HOST_GID" "$HOST_GROUP"; \
        elif [ -n "$existing_group" ]; then \
            groupmod --new-name "$HOST_GROUP" "$existing_group"; \
        else \
            groupadd --gid "$HOST_GID" "$HOST_GROUP"; \
        fi; \
    fi; \
    useradd --uid "$HOST_UID" --gid "$HOST_GID" --home-dir "$USER_HOME" --create-home --shell /bin/bash "$HOST_USER"; \
    install -d -o ${HOST_USER} -g ${HOST_GROUP} /recordings \
    && chown ${HOST_USER}:${HOST_GROUP} /var/www/html; \
    printf '%s\n' \
        'unset HISTFILE' \
        "alias pd='pushd . > /dev/null'" \
        "alias artisan='php artisan'" \
        "alias xon='export XDEBUG_SESSION=phpstorm'" \
        "alias xoff='unset XDEBUG_SESSION'" \
        "PS1='\[\e[01;92m\]\u@\h \[\e[01;94m\]\w>\[\e[0;37m\]'" >> "$USER_HOME/.bashrc"

COPY --from=composer /usr/bin/composer /usr/local/bin/composer

COPY --chown=${HOST_UID}:${HOST_GID} mc ${USER_HOME}/.config/mc/

ENV LANG=C.UTF-8
USER ${HOST_USER}:${HOST_GROUP}

ENTRYPOINT ["tail", "-f", "/dev/null"]
