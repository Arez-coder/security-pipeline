# ============================
# 1) Build stage
# ============================
FROM node:20-alpine AS build

WORKDIR /app

# Install deps first (better caching)
COPY package*.json ./
RUN npm ci

# Copy source & build
COPY . .
RUN npm run build


# ============================
# 2) Runtime stage (Nginx)
# ============================
FROM nginx:1.27-alpine

# Remove default config and add our own
RUN rm -f /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy build output only
COPY --from=build /app/dist /usr/share/nginx/html

# Security hardening
RUN adduser -D -g '' appuser \
  && chown -R appuser:appuser /usr/share/nginx/html /var/cache/nginx /var/run

USER appuser

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1

CMD ["nginx", "-g", "daemon off;"]


