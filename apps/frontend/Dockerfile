# ---------- Base (shared) ----------
FROM node:20-alpine AS base
WORKDIR /app
# sharp / next-image deps on alpine
RUN apk add --no-cache libc6-compat

# ---------- Dependencies cache ----------
FROM base AS deps
COPY package.json package-lock.json* ./
RUN npm ci

# ---------- Builder ----------
FROM base AS builder
# Copy node_modules from deps layer
COPY --from=deps /app/node_modules ./node_modules
# Copy source
COPY . .
# Build-time public env (Next.js inlines NEXT_PUBLIC_* at build time)
ARG NEXT_PUBLIC_API_BASE_URL=http://localhost:8080
ENV NEXT_PUBLIC_API_BASE_URL=${NEXT_PUBLIC_API_BASE_URL}
ENV NODE_ENV=production
RUN npm run build

# ---------- Runner ----------
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3000
# Run as non-root
RUN addgroup -S nextjs && adduser -S nextjs -G nextjs
# Copy the minimal standalone output
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
# Optional: healthcheck script could be added here
USER nextjs
EXPOSE 3000
# .next/standalone contains server.js entrypoint
CMD ["node", "server.js"]
