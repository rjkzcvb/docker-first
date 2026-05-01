FROM postgres:16-alpine

# Устанавливаем переменные окружения для инициализации
ENV POSTGRES_USER=${POSTGRES_USER} \
    POSTGRES_DB=${POSTGRES_DB} \
    POSTGRES_PASSWORD=${POSTGRES_PASSWORD}

# Копируем скрипт инициализации
COPY init.sql /docker-entrypoint-initdb.d/

# Настраиваем права доступа для скриптов
RUN chmod 755 /docker-entrypoint-initdb.d/init.sql && \
    chown postgres:postgres /docker-entrypoint-initdb.d/init.sql

# Healthcheck для PostgreSQL
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=5 \
  CMD pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB} || exit 1

# Порт PostgreSQL
EXPOSE 5432

# Запуск от пользователя postgres
USER postgres
