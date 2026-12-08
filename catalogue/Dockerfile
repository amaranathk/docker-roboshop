FROM node:20.19.5-alpine3.21 AS builder
WORKDIR /opt/server
COPY *.json /opt/server
COPY *.js /opt/server/
RUN npm install


FROM node:20.19.5-alpine3.21
WORKDIR /opt/server
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /opt/server
EXPOSE 8080
LABEL com.project="roboshop" \
      component="catalogue" \
      created_by="amaranath"
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
COPY --from=builder --chown=roboshop:roboshop /opt/server /opt/server
USER roboshop
CMD ["node"]
ENTRYPOINT ["server.js"]
