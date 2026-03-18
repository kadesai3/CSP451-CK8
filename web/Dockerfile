# ============================================
# UrbanEats Web App — Production Dockerfile
# Multi-stage build for minimal image size
# ============================================

# --- Stage 1: install dependencies ---
FROM node:18-alpine AS deps
LABEL stage="builder"
WORKDIR /srv/web
COPY package*.json ./
RUN npm ci --omit=dev

# --- Stage 2: production runtime ---
FROM node:18-alpine
LABEL maintainer="urbaneats-team"
LABEL description="UrbanEats customer-facing web application"
WORKDIR /srv/web

# Create a non-root user for security
RUN addgroup -S eatsuser && adduser -S eatsuser -G eatsuser

# Bring in only what we need from the builder
COPY --from=deps /srv/web/node_modules ./node_modules
COPY server.js ./
COPY public ./public

# Drop root privileges
USER eatsuser

EXPOSE 3000

# Verify the app is responding every 25 seconds
HEALTHCHECK --interval=25s --timeout=4s --start-period=8s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1

CMD ["node", "server.js"]
