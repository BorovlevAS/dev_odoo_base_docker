FROM python:3.8-bullseye
ARG DOCKER_ODOO_UID=1000  
ARG DOCKER_ODOO_GID=1000
ARG PG_MAJOR=12

SHELL ["/bin/bash", "-euxo", "pipefail", "-c"]

ENV LANG=C.UTF-8

# Debian 11 (bullseye) is EOL: its packages were moved to archive.debian.org
RUN printf '%s\n' \
    'deb http://archive.debian.org/debian bullseye main' \
    'deb http://archive.debian.org/debian bullseye-updates main' \
    'deb http://archive.debian.org/debian-security bullseye-security main' \
    > /etc/apt/sources.list \
    && rm -f /etc/apt/sources.list.d/debian.sources

RUN set -eux; \
    apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl gnupg dirmngr \
    && echo 'deb https://apt-archive.postgresql.org/pub/repos/apt/ bullseye-pgdg main' > /etc/apt/sources.list.d/pgdg.list \
    && GNUPGHOME="$(mktemp -d)" \
    && export GNUPGHOME \
    && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8' \
    && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}" \
    && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc \
    && gpgconf --kill all \
    && rm -rf "$GNUPGHOME" \
    && curl -fsSL https://deb.nodesource.com/setup_18.x | bash -

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    bash-completion \
    fonts-noto-cjk \
    git \
    openssh-client \
    build-essential python3-dev \
    libjpeg-dev libjpeg62-turbo-dev liblcms2-dev \
    libldap2-dev libsasl2-dev libssl-dev \
    libfontconfig libfribidi-dev libharfbuzz-dev \
    libopenjp2-7-dev libpq-dev libtiff5-dev libwebp-dev \
    libxml2-dev libxcb1-dev libxslt1-dev \
    nodejs \
    postgresql-client-${PG_MAJOR} \
    python3-magic python3-num2words python3-odf python3-pdfminer python3-venv \
    python3-phonenumbers python3-pip python3-qrcode python3-renderpm python3-pyldap \
    python3-slugify python3-vobject python3-watchdog python3-xlrd python3-xlwt \
    sudo wget xvfb xz-utils zlib1g-dev \
    && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-2/wkhtmltox_0.12.6.1-2.bullseye_amd64.deb \
    && echo 'cecbf5a6abbd68d324a7cd6c51ec843d71e98951 wkhtmltox.deb' | sha1sum -c - \
    && apt-get install -y --no-install-recommends ./wkhtmltox.deb \
    && rm -rf /var/lib/apt/lists/* wkhtmltox.deb


RUN groupadd --gid ${DOCKER_ODOO_GID} odoo \
    && useradd odoo -u ${DOCKER_ODOO_UID} -g ${DOCKER_ODOO_GID} -m -s /bin/bash \
    && usermod -aG sudo odoo \
    && echo "odoo ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/odoo \
    && chmod 0440 /etc/sudoers.d/odoo \
    && echo "export PATH=\"\$PATH:/home/odoo/.local/bin\"" >> /home/odoo/.bashrc

RUN mkdir -p /workspace/extra_addons \
    /workspace/conf \
    /workspace/odoo \
    /opt/odoo \
    && chown -R odoo:odoo /workspace /opt/odoo

WORKDIR /usr/local/lib

RUN npm install -g npm@10 less \
    && npm install --global prettier @prettier/plugin-xml prettier-plugin-sql \
    && npm cache clean --force

COPY conf/odoo-server.conf /workspace/conf/odoo-server.conf

USER odoo
ENV VIRTUAL_ENV=/opt/odoo/venv
RUN python3 -m venv $VIRTUAL_ENV
ENV PATH="$VIRTUAL_ENV/bin:$PATH"
WORKDIR /workspace

# https://github.com/gevent/gevent/issues/2076 - install specific gevent version to avoid build errors
RUN "$VIRTUAL_ENV/bin/python" -m pip install --upgrade pip setuptools wheel debugpy pre-commit \
    && "$VIRTUAL_ENV/bin/python" -m pip install -r https://raw.githubusercontent.com/odoo/odoo/refs/heads/14.0/requirements.txt

# Expose Odoo services
EXPOSE 8069 8071 8072

ENV ODOO_RC=/workspace/conf/odoo-server.conf