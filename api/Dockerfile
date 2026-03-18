# ============================================
# UrbanEats Orders API — Production Dockerfile
# Connects to PostgreSQL, Redis, and RabbitMQ
# ============================================

# --- Stage 1: install dependencies ---
FROM node:18-alpine AS deps
LABEL stage="builder"
WORKDIR /srv/api
COPY package*.json ./
RUN npm ci --omit=dev

# --- Stage 2: production runtime ---
FROM node:18-alpine
LABEL maintainer="urbaneats-team"
LABEL description="UrbanEats orders REST API service"
WORKDIR /srv/api

# Create a non-root user for security
RUN addgroup -S eatsuser && adduser -S eatsuser -G eatsuser

# Copy only production artifacts from builder
COPY --from=deps /srv/api/node_modules ./node_modules
COPY server.js ./
COPY package.json ./

# Drop root privileges
USER eatsuser

EXPOSE 4000

# Check API health by hitting the /health endpoint
HEALTHCHECK --interval=25s --timeout=4s --start-period=12s --retries=3 \
  CMD wget -qO- http://127.0.0.1:4000/health || exit 1

CMD ["node", "server.js"]
