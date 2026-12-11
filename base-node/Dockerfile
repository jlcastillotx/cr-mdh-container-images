# Imagen base del runtime de Next.js (pipeline 1 -> ECR "base-node").
# Las imágenes de aplicación la usan con: ARG BASE_IMAGE / FROM ${BASE_IMAGE}
# Alpine fijado: el escaneo de ECR (Amazon Inspector) responde UNSUPPORTED_IMAGE con Alpine 3.25, al que apunta
# node:22-alpine desde el 2026-12-04. Subir de versión solo cuando Inspector la soporte.
FROM public.ecr.aws/docker/library/node:22-alpine3.24

# Parches de seguridad del sistema base (el escaneo de ECR bloquea hallazgos CRITICAL).
RUN apk upgrade --no-cache \
    && apk add --no-cache tini curl
# npm 11: el npm 10 que trae node:22 incluye cross-spawn 7.0.6 (CVE CRITICAL en Inspector); npm 11 ya no lo usa.
RUN npm install -g npm@11 --no-audit --no-fund \
    && npm cache clean --force

ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000

WORKDIR /app
RUN chown node:node /app

# La aplicación corre sin privilegios (usuario "node" de la imagen oficial).
USER node

EXPOSE 3000
ENTRYPOINT ["/sbin/tini", "--"]
