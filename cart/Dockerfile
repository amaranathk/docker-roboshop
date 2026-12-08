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
      component="cart" \
      created_by="amaranath"
ENV REDIS_HOST="redis" \
    CATALOGUE_HOST="catalogue" \ 
    CATALOGUE_PORT="8080"
COPY --from=builder --chown=roboshop:roboshop /opt/server /opt/server
USER roboshop
CMD ["node"]
ENTRYPOINT ["server.js"]


# FROM node:20
# WORKDIR /opt/server
# COPY *.json /opt/server
# COPY *.js /opt/server/
# RUN npm install
# ENV REDIS_HOST="redis" \
#     CATALOGUE_HOST="catalogue" \ 
#     CATALOGUE_PORT="8080"
# CMD ["node", "server.js"]