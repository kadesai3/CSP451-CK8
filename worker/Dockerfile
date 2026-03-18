# ============================================
# UrbanEats Notification Worker — Dockerfile
# Background consumer, no HTTP ports needed
# ============================================

# --- Stage 1: install dependencies ---
FROM node:18-alpine AS deps
LABEL stage="builder"
WORKDIR /srv/worker
COPY package*.json ./
RUN npm ci --omit=dev

# --- Stage 2: production runtime ---
FROM node:18-alpine
LABEL maintainer="urbaneats-team"
LABEL description="UrbanEats background notification worker"
WORKDIR /srv/worker

# Create a non-root user for security
RUN addgroup -S eatsuser && adduser -S eatsuser -G eatsuser

# Copy only the runtime files from builder
COPY --from=deps /srv/worker/node_modules ./node_modules
COPY worker.js ./

# Drop root privileges
USER eatsuser

# No EXPOSE — this is a background worker with no HTTP endpoint
# Use process check instead of HTTP healthcheck
HEALTHCHECK --interval=25s --timeout=4s --start-period=18s --retries=3 \
  CMD pgrep -x node || exit 1

CMD ["node", "worker.js"]
