# Imagen base del runtime de Next.js (pipeline 1 -> ECR "base-node").
# Las imágenes de aplicación la usan con: ARG BASE_IMAGE / FROM ${BASE_IMAGE}
FROM public.ecr.aws/docker/library/node:22-alpine

# Parches de seguridad del sistema base (el escaneo de ECR bloquea hallazgos CRITICAL).
RUN apk upgrade --no-cache \
    && apk add --no-cache tini curl

ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000

WORKDIR /app
RUN chown node:node /app

# La aplicación corre sin privilegios (usuario "node" de la imagen oficial).
USER node

EXPOSE 3000
ENTRYPOINT ["/sbin/tini", "--"]
