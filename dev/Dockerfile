# Imagen de DESARROLLO (no es la de producción). El .dockerignore deja fuera los .env.
FROM node:22-slim
WORKDIR /app
COPY package.json ./
RUN npm install --no-audit --no-fund
COPY . .
