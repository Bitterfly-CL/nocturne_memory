FROM python:3.12-slim

# 安装系统依赖（libpq-dev 供 asyncpg/psycopg2 编译，build-essential 供 C 扩展和标准库头文件，postgresql-client 供 pg_dump 备份）
# 添加 PostgreSQL 官方源并安装客户端
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        curl \
        ca-certificates \
        gnupg \
        build-essential \
        libc6-dev \
        libpq-dev \
    && mkdir -p /usr/share/postgresql-common/pgdg \
    && curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc \
       -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
    && . /etc/os-release \
    && echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt ${VERSION_CODENAME}-pgdg main" \
       > /etc/apt/sources.list.d/pgdg.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends postgresql-client-18 \
    && rm -rf /var/lib/apt/lists/*

RUN update-alternatives --install /usr/bin/pg_dump pg_dump /usr/lib/postgresql/18/bin/pg_dump 100
RUN update-alternatives --set pg_dump /usr/lib/postgresql/18/bin/pg_dump
WORKDIR /app

# 优先复制 requirements.txt 以利用 Docker 层缓存
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 复制剩余源码
COPY . .

# 创建非 root 用户以提升安全性
RUN adduser --disabled-password --gecos '' appuser \
    && chown -R appuser:appuser /app

# 预创建运行时目录，避免挂载卷后首次写入遇到权限问题
RUN mkdir -p /app/snapshots /app/backups \
    && chown appuser:appuser /app/snapshots /app/backups


RUN mkdir -p /app/config && chmod 777 /app/config
ENV CONFIG_PATH=/app/config/config.json

USER appuser

CMD ["python", "run_sse.py"]
