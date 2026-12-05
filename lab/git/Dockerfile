# Servidor git somente leitura para o Fleet do laboratorio ler a branch
# local sem precisar publicar no GitHub.
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
RUN apk add --no-cache git-daemon \
 && git config --system --add safe.directory '*'
USER 1000:1000
EXPOSE 9418
ENTRYPOINT ["git", "daemon", "--reuseaddr", "--base-path=/srv", "--export-all", "/srv"]
