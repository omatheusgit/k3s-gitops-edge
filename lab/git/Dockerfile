# Servidor git somente leitura para o Fleet do laboratorio ler a branch
# local sem precisar publicar no GitHub.
FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk add --no-cache git-daemon \
 && git config --system --add safe.directory '*'
USER 1000:1000
EXPOSE 9418
ENTRYPOINT ["git", "daemon", "--reuseaddr", "--base-path=/srv", "--export-all", "/srv"]
