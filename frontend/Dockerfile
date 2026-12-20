FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY public ./public
COPY src ./src
ENV REACT_APP_DEV_API=/dev REACT_APP_PROD_API=/prod CI=false DISABLE_ESLINT_PLUGIN=true NODE_OPTIONS=--max-old-space-size=2048
RUN npm run build
FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 3000
CMD ["nginx", "-g", "daemon off;"]
