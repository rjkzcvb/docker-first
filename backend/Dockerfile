FROM node:20-alpine AS deps
# Устанавливаем рабочую директорию
WORKDIR /app
# Копируем файлы с зависимостями
COPY package*.json ./
# Устанавливаем зависимости (используем --only=production для production сборки)
RUN npm ci --only=production
# Stage 2: Builder (если нужны dev зависимости)
FROM node:20-alpine AS builder
WORKDIR /app
# Копируем зависимости из первого этапа
COPY --from=deps /app/node_modules ./node_modules
COPY . .
# Stage 3: Runner (финальный образ)
FROM node:20-alpine AS runner
# Создаём непривилегированного пользователя
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
# Устанавливаем рабочую директорию
WORKDIR /app
# Копируем собранные файлы
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/server.js ./
COPY --from=builder --chown=nodejs:nodejs /app/db.js ./
# Переключаемся на непривилегированного пользователя
USER nodejs
# Порт приложения
EXPOSE 3000
# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {r.statusCode === 200 ? process.exit(0) : process.exit(1)})"
# Запуск приложения
CMD ["node", "server.js"]
