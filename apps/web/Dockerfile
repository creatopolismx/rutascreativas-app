# --- Build Web ---
FROM node:20-alpine AS base
WORKDIR /app
COPY package.json package-lock.json* .npmrc* ./
COPY packages ./packages
COPY apps/web/package.json ./apps/web/package.json
COPY apps/web/tsconfig.json ./apps/web/tsconfig.json
COPY apps/web/next.config.js ./apps/web/next.config.js
RUN npm install --workspaces

COPY apps/web ./apps/web
RUN npm --workspace @rutascreativas/web run build

# --- Runtime ---
FROM node:20-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app/apps/web

COPY --from=base /app/node_modules /app/node_modules
COPY --from=base /app/apps/web/.next ./.next
COPY --from=base /app/apps/web/package.json ./package.json
COPY --from=base /app/apps/web/next.config.js ./next.config.js

EXPOSE 3000
CMD ["npx", "next", "start", "-p", "3000"]
