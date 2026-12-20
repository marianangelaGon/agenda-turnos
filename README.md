# Agenda Turnos - Portal Web de Atención Ambulatoria

Portal web estático contenedorizado con Nginx y Docker para la gestión informativa de especialidades, horarios médicos y verificación operativa mediante un pipeline CI/CD en GitHub Actions.

## Estructura del Proyecto
- `src/`: Código fuente estático (`index.html`, `styles.css`, `verificacion.html`).
- `Dockerfile`: Definición de construcción de imagen basada en `nginx:1.27-alpine`.
- `compose.yaml`: Orquestación local en puerto `8080`, límites de recursos y healthcheck.
- `.github/workflows/ci-cd.yml`: Pipeline automatizado de `build`, `test` y `deploy` .

## Ejecución Local
1. Validar configuración:
   ```bash
   docker compose config
   ```
2. Construir y levantar el servicio:
   ```bash
   docker compose up -d --build
   ```
3. Verificar estado y endpoints:
   ```bash
   docker compose ps
   curl -i http://localhost:8080/verificacion.html
   ```
4. Monitoreo básico:
   ```bash
   docker logs agenda-turnos-web
   docker stats --no-stream agenda-turnos-web
   ```
5. Detener y limpiar entorno:
   ```bash
   docker compose down --volumes
   ```
