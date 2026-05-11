# Etapa 1: instalación de dependencias
FROM node:18-alpine AS deps

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev


# Etapa 2: imagen final liviana y segura
FROM node:18-alpine

WORKDIR /app

# Crear usuario no root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copiar dependencias desde la etapa anterior
COPY --from=deps /app/node_modules ./node_modules

# Copiar código fuente
COPY package*.json ./
COPY server.js ./

# Cambiar dueño de archivos
RUN chown -R appuser:appgroup /app

USER appuser

EXPOSE 3001

CMD ["npm", "start"]