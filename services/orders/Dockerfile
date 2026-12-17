# Stage 1: Build the TypeScript application
FROM node:24-alpine AS builder

WORKDIR /app

# Install dependencies needed for compilation
COPY package*.json ./
RUN npm ci

# Copy source and compile TypeScript
COPY . .
RUN npm run build


# Stage 2: Production runtime
FROM node:24-alpine AS production

WORKDIR /app
ENV NODE_ENV=production

# Install production dependencies only
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Copy compiled application from the builder stage
COPY --chown=node:node --from=builder /app/dist ./dist

# Run the service as the unprivileged node user
USER node

EXPOSE 3001

CMD ["node", "dist/server.js"]
