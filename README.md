# cr-mdh-container-images

Imágenes base del Portal Gobierno Nacional. Las construye el **pipeline 1** (`portal-gob-<entorno>-base-images`),
las sube a ECR, espera el escaneo (falla si hay hallazgos `CRITICAL`) y publica la referencia en Parameter Store
para que el pipeline 2 la use en el `FROM` de las imágenes de aplicación.

| Carpeta | Repositorio ECR | Uso |
|---|---|---|
| `base-node/` | `base-node` | Runtime de Next.js (público, editor y privado) |
| `base-php-drupal/` | `base-php-drupal` | PHP 8.3 + Apache para Drupal |

## Reglas

- Cada carpeta tiene un único `Dockerfile` y es el contexto de construcción. Los nombres de carpeta los fija
  la variable `base_image_contexts` del módulo `pipelines`: no renombrarlas sin cambiar el IaC.
- El pipeline se dispara solo con cambios en `base-node/**` o `base-php-drupal/**` (rama `develop` en dev).
- Al cambiar una imagen base, el pipeline 2 reconstruye las imágenes de aplicación en su siguiente ejecución.
- Sin secretos ni credenciales en este repositorio.

## Probar en local

```bash
docker build -t base-node:local base-node
docker build -t base-php-drupal:local base-php-drupal
```
