# --- Base deps ---
FROM node:20-alpine AS base
WORKDIR /app
COPY package.json package-lock.json* .npmrc* ./
COPY packages ./packages
COPY apps/api/package.json ./apps/api/package.json
COPY apps/web/package.json ./apps/web/package.json
RUN npm install --workspaces

# Generate Prisma client
RUN npm run db:generate && npm --workspace @rutascreativas/db run build

# --- Build API ---
FROM base AS build-api
WORKDIR /app
COPY apps/api ./apps/api
RUN npm --workspace @rutascreativas/api run build

# --- Runtime ---
FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production

# Copy only needed files
COPY --from=base /app/node_modules ./node_modules
COPY --from=base /app/packages ./packages
COPY --from=build-api /app/apps/api/dist ./apps/api/dist
COPY apps/api/package.json ./apps/api/package.json

EXPOSE 4000
CMD ["sh", "-lc", "npx prisma migrate deploy --schema packages/db/prisma/schema.prisma && node apps/api/dist/index.js"]
