FROM nginx:alpine
LABEL maintainer="Cloud Engineering Team"
COPY app/ /usr/share/nginx/html/
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80