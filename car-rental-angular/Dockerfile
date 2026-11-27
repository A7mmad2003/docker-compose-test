FROM node:20-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    NODE_OPTIONS="--dns-result-order=ipv4first" \
    npm ci --no-audit --no-fund \
        --maxsockets=3 \
        --fetch-retries=8 \
        --fetch-retry-mintimeout=5000 \
        --fetch-retry-maxtimeout=60000 \
        --fetch-timeout=120000

COPY . .
RUN npm run build -- --configuration production


FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/car-rental-angular/browser /usr/share/nginx/html
EXPOSE 80
ENTRYPOINT ["nginx", "-g", "daemon off;"]