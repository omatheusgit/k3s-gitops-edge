FROM python:3.15-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d AS deps
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --target /deps -r requirements.txt

FROM python:3.15-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d
# Correcoes de seguranca do Debian e sem pip em runtime: as dependencias ja
# vieram prontas do estagio anterior, e o pip traz bibliotecas vendorizadas
# que so aumentam a superficie de ataque.
RUN apt-get update \
 && apt-get -y upgrade \
 && rm -rf /var/lib/apt/lists/* \
 && python -m pip uninstall -y pip \
 && useradd --uid 10001 --user-group --no-create-home --shell /usr/sbin/nologin eventos
ENV PYTHONPATH=/deps:/app \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
COPY --from=deps /deps /deps
COPY eventos /app/eventos
USER 10001:10001
ENTRYPOINT ["python", "-m", "eventos"]
