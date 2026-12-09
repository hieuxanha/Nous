# Stage 1: Build Angular production bundle bang Node 22
FROM node:22-alpine AS build
WORKDIR /app

# Copy package.json va package-lock.json truoc de cache npm ci
COPY package*.json ./
RUN npm ci

# Copy toan bo source va build
COPY . .
RUN npm run build

# Stage 2: Serve static files bang Nginx
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/fe/browser /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
