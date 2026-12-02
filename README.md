# NEXO — Módulo de gestión de inventario

Solución DevOps del caso **NEXO**, sistema de gestión del comercio ALMACÉN DOÑA
PATY. Este repositorio implementa una parte acotada —el **módulo de inventario**—
como una API REST contenerizada, con control de versiones, Integración Continua,
Entrega Continua, Infraestructura como Código, **monitoreo, pruebas automatizadas
y seguridad DevOps**.

> **Integrantes:** Benjamín Nabarro — Sebastián Morales
> **Asignatura:** DevOps (TILE23) · INACAP

---

## Mapa de la evidencia (Unidad 3 — criterios 3.3 y 3.4)

Dónde encontrar cada componente requerido por la evaluación:

| # | Componente | Dónde está |
|---|---|---|
| 1 | Selección y descripción del caso | Este README · [`docs/INFORME.md`](docs/INFORME.md) |
| 2 | Definición de requerimientos | [`docs/INFORME.md`](docs/INFORME.md) · §1 de este README |
| 3 | Diseño de arquitectura Cloud + diagrama | [`docs/arquitectura.md`](docs/arquitectura.md) |
| 4 | Implementación mediante IaC | [`infra/`](infra) (Terraform) · [`render.yaml`](render.yaml) |
| 5 | Uso de servicios de Cloud Computing | Render (web service + PostgreSQL gestionado) — equivalentes a AWS |
| 6 | Integración de herramientas DevOps | [`.github/workflows/`](.github/workflows) · [`Dockerfile`](Dockerfile) |
| 7 | Seguridad DevOps (mínimo privilegio, IAM) | [`security/roles.sql`](security/roles.sql) · [`docs/SEGURIDAD.md`](docs/SEGURIDAD.md) |
| 8 | Monitoreo y trazabilidad | [`docs/MONITOREO.md`](docs/MONITOREO.md) · `/metrics` · `/dashboard` |
| 9 | Evidencias de funcionamiento | Video 3–5 min (enlace en el informe) · app en vivo |
| 10 | Documentación en el repositorio | Este README y la carpeta [`docs/`](docs) |
| 11 | Reflexión final del equipo | [`docs/REFLEXION.md`](docs/REFLEXION.md) |

**Criterio 3.4 (servicios de Cloud Computing):** el proyecto se despliega en
**Render** (servicio web + base de datos PostgreSQL gestionada), utilizado como
equivalente a los servicios de AWS. La correspondencia con AWS (IAM, CloudWatch,
CloudTrail, CodeBuild) se detalla en [`docs/INFORME.md`](docs/INFORME.md) y
[`docs/SEGURIDAD.md`](docs/SEGURIDAD.md).

**Enlaces en vivo:**
`/health` · `/metrics` · `/dashboard` de `https://nexo-inventario.onrender.com`.

---

## 1. Requerimientos del proyecto

| Aspecto | Definición |
|---|---|
| Lenguaje / framework | Node.js 20 + Express |
| Base de datos | PostgreSQL 16 |
| Servicios | API de inventario (`/api/productos`) + base de datos |
| Puertos | 3000 (app), 5432 (BD) |
| Persistencia | Tabla `productos` (volumen local / instancia gestionada en la nube) |
| Variables de entorno | `NODE_ENV`, `PORT`, `DATABASE_URL` o `DB_*` |
| Proveedor Cloud | Render (capa gratuita) |
| Herramienta IaC | Terraform (`/infra`) — alternativa: `render.yaml` |

## 2. Estructura del repositorio

```
nexo-inventario/
├── src/                  # Aplicación (Express): rutas, controladores, BD, middleware
│   ├── middleware/       # observabilidad y seguridad (headers)
│   ├── logger.js         # logging estructurado JSON
│   ├── metrics.js        # métricas en memoria (formato Prometheus)
│   └── dashboard.html    # panel de monitoreo
├── tests/                # Pruebas automatizadas (Jest + supertest)
├── db/init.sql           # Esquema y datos de ejemplo
├── security/roles.sql    # Rol de base de datos de mínimo privilegio
├── Dockerfile            # Imagen de la aplicación (multi-etapa)
├── docker-compose.yml    # Orquestación local: app + PostgreSQL
├── .github/workflows/    # ci.yml (CI + seguridad) y cd.yml (Entrega Continua)
├── infra/                # Infraestructura como Código (Terraform)
├── render.yaml           # IaC alternativa (Blueprint declarativo)
├── docs/                 # Arquitectura, monitoreo, seguridad, informe y reflexión
└── CHANGELOG.md          # Versiones desplegadas
```

## 3. Ejecutar en local

### Opción A — con Docker (recomendada)

```bash
docker compose up --build
```

Levanta la app y PostgreSQL. Prueba:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/api/productos
```

### Opción B — sin Docker

```bash
cp .env.example .env      # ajusta las variables
npm install
npm test                  # ejecuta las pruebas
npm start
```

## 4. Control de versiones

- Repositorio Git con `README`, `.gitignore` y estructura de carpetas definida.
- Estrategia de ramas: `main` (estable) y ramas de funcionalidad `feature/*`
  integradas mediante **Pull Requests** revisados por otro integrante.
- Commits descriptivos siguiendo Conventional Commits (`feat:`, `fix:`, `docs:`…).
- El historial evidencia la participación de todos los integrantes.

## 5. Integración Continua

`.github/workflows/ci.yml` se ejecuta en cada push/PR y realiza:
instalar dependencias → **lint** → **pruebas** → **build de la imagen**. Además,
un job independiente ejecuta el **escaneo de seguridad (DevSecOps)**. Ver el
diagrama en [`docs/pipeline.md`](docs/pipeline.md).

## 6. Contenedores

- `Dockerfile` multi-etapa, usuario sin privilegios y `HEALTHCHECK`.
- `docker-compose.yml` orquesta la aplicación y la base de datos.

## 7. Entrega Continua e IaC

### Infraestructura como Código (Terraform)

```bash
cd infra
cp terraform.tfvars.example terraform.tfvars   # completa tus valores (no se versiona)
export TF_VAR_render_api_key=rnd_xxx           # secreto, nunca en el código
terraform init
terraform plan
terraform apply     # aprovisiona el ambiente Cloud
# ...
terraform destroy   # elimina el ambiente a partir del mismo código
```

> Alternativa declarativa: conectar el repositorio en Render como **Blueprint**
> para que lea `render.yaml`.

### Entrega Continua

`.github/workflows/cd.yml` se dispara al publicar una etiqueta `vX.Y.Z`:
construye y publica la imagen y dispara el despliegue en Render mediante un
**Deploy Hook**. Las credenciales se gestionan como **secretos** del repositorio
(`RENDER_DEPLOY_HOOK_URL`), nunca escritas en el código.

## 8. Unidad 3 — Monitoreo, pruebas y seguridad DevSecOps

La Unidad 3 extiende este proyecto con un sistema de gestión de la configuración
que fortalece la operación, la trazabilidad y la seguridad del entorno desplegado:

- **Monitoreo y logging (3.1):** logging estructurado JSON, endpoint `/metrics`
  en formato Prometheus y un **dashboard** en `/dashboard` que visualiza en tiempo
  real el estado del servicio. Detalle en [`docs/MONITOREO.md`](docs/MONITOREO.md).
- **Pruebas automatizadas (3.2):** **18 pruebas** (Jest + supertest) ejecutadas en
  el pipeline, incluidas las de métricas, dashboard y encabezados de seguridad.
- **Seguridad DevSecOps (3.3):** mínimo privilegio en la BD
  ([`security/roles.sql`](security/roles.sql)), gestión de secretos, encabezados
  de seguridad y un **job de escaneo** (`npm audit`) en el pipeline. Detalle en
  [`docs/SEGURIDAD.md`](docs/SEGURIDAD.md).
- **Informe de la unidad:** [`docs/INFORME.md`](docs/INFORME.md).
- **Reflexión final del equipo:** [`docs/REFLEXION.md`](docs/REFLEXION.md).

Prueba rápida de los endpoints en local o en la nube:

```bash
curl http://localhost:3000/metrics      # métricas de monitoreo
curl http://localhost:3000/metrics.json # métricas en JSON (las consume el dashboard)
curl -i http://localhost:3000/health    # ver encabezados de seguridad
# Dashboard: abrir /dashboard en el navegador
```

## 9. Seguridad

- No se versionan credenciales, tokens ni claves (`.env` y `*.tfvars` están en
  `.gitignore`).
- Las credenciales se inyectan mediante variables de entorno y **secretos** de
  la plataforma (GitHub Actions / Render).

## Licencia

MIT.
