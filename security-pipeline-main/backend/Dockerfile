# ============================
# 1) Dependencies stage
# ============================
FROM node:20-alpine AS deps
WORKDIR /app

# Install dependencies first for caching
COPY package*.json ./
RUN npm ci --only=production


# ============================
# 2) Build stage (if you have TS / build step)
# ============================
FROM node:20-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
# If you have TypeScript / build:
# RUN npm run build


# ============================
# 3) Runtime stage
# ============================
FROM node:20-alpine AS runtime
WORKDIR /app

ENV NODE_ENV=production
ENV PORT=5000

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy production deps
COPY --from=deps /app/node_modules ./node_modules

# Copy app source (or build output)
COPY --from=build /app ./

# If you use build output (recommended):
# COPY --from=build /app/dist ./dist
# CMD ["node", "dist/index.js"]

# If your entry is plain JS:
# CMD ["node", "server.js"]

USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:${PORT}/health || exit 1

CMD ["node", "index.js"]



