FROM node:20-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm install

COPY src ./src

EXPOSE 5000

CMD ["node", "src/server.js"]

# docker run -p 5000:5000 \
#   -e MONGO_URI=your_mongo_uri \
#   -e UPSTASH_REDIS_REST_URL=your_upstash_url \
#   -e UPSTASH_REDIS_REST_TOKEN=your_upstash_token \
#   backend-image-name
# Replace backend-image-name 