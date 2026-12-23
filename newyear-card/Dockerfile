FROM --platform=linux/amd64 busybox:1.37.0-musl

ARG VENDOR="newyear-card"
ARG SOURCE="index.html"
ARG LICENSES="NOASSERTION"
LABEL org.opencontainers.image.title="Новогодняя открытка" \
      org.opencontainers.image.description="Интерактивная HTML-открытка с обратным отсчётом и салютом" \
      org.opencontainers.image.vendor="$VENDOR" \
      org.opencontainers.image.version="1.0.0" \
      org.opencontainers.image.source="$SOURCE" \
      org.opencontainers.image.licenses="$LICENSES"

RUN addgroup -g 1000 card && adduser -D -H -u 1000 -G card card
WORKDIR /www
RUN chown 1000:1000 /www
COPY --chown=1000:1000 index.html /www/
USER 1000:1000
EXPOSE 8080
CMD ["sh", "-c", "exec httpd -f -vv -p 0.0.0.0:${PORT:-8080} -h /www"]
