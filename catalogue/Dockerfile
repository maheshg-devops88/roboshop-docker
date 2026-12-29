FROM node:20.20.2-alpine3.22 AS builder
WORKDIR /app 
COPY *.js . 
COPY package.json .  
RUN npm install 



#FROM node:20
FROM node:20.20.2-alpine3.22
WORKDIR /app 
COPY --from=builder /app /app
ENV MONGO=true
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop 
RUN chown -R roboshop:roboshop /app
USER roboshop
ENTRYPOINT ["node"]
CMD [ "server.js" ]




