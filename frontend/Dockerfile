# Stage 1: Build aplikasi React
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Sajikan pakai Nginx
FROM nginx:alpine
# Copy hasil build ke folder standar Nginx
COPY --from=build /app/dist /usr/share/nginx/html
# Copy config Nginx internal kita (kita buat di langkah 2)
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
