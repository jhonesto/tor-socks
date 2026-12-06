FROM alpine:latest

RUN apk --no-cache upgrade && \
    apk --no-cache add tor && \
    echo "Log notice stdout" >> /etc/torrc && \
    echo "SocksPort 0.0.0.0:9150" >> /etc/torrc

EXPOSE 9150

CMD ["tor", "-f", "/etc/torrc"]
