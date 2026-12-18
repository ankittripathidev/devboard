# ============================================================
# Stage 1: Build React/Vite Application
# ============================================================
FROM node:24-alpine AS builder

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci

# Build production files
COPY . .
RUN npm run build


# Stage 2 — small image that only serves the build (no nginx)
FROM node:22-alpine
RUN npm install -g vite@5 && npm cache clean --force
COPY --from=build /app/dist ./dist
COPY vite.preview.config.js ./vite.config.js
EXPOSE 4173
CMD ["vite", "preview", "--host", "0.0.0.0", "--port", "4173"]