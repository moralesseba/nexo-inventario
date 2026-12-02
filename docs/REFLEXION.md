# Reflexión final del equipo

**Integrantes:** Benjamín Nabarro — Sebastián Morales
**Asignatura:** DevOps (TILE23) · INACAP · Unidad 3

## Aprendizajes obtenidos

El principal aprendizaje fue entender que llevar un servicio a producción no termina cuando "funciona": debe poder observarse, probarse y protegerse de forma continua. En la Unidad 2 dejamos NEXO desplegado; en esta unidad comprendimos que esa base recién adquiere valor operativo cuando se le agrega monitoreo, pruebas automatizadas integradas al pipeline y controles de seguridad. Pasar de "subir el código" a "operar el servicio" fue el salto conceptual más importante.

## Decisiones técnicas más relevantes

- Mantener el stack ya desplegado (Render + GitHub Actions) usando equivalentes a AWS en lugar de migrar a servicios nativos de AWS, priorizando la continuidad del proyecto, reducir complejidad y evitar costos: CloudWatch → logs JSON y /metrics, CloudTrail → logging estructurado por solicitud, IAM → rol de base de datos de mínimo privilegio, CodeBuild → ejecución de pruebas y escaneo en el pipeline.
- Logging estructurado en JSON sin dependencias externas, para que los registros sean filtrables y exportables sin agregar superficie de ataque.
- Seguridad integrada al pipeline (DevSecOps): un job que ejecuta npm audit sobre dependencias de producción y bloquea la entrega ante vulnerabilidades altas, más la verificación de que no se versionen secretos.
- Principio de mínimo privilegio con un rol de aplicación acotado, en vez de conectarnos con el usuario dueño de la base.

## Dificultades enfrentadas

- El escaneo de seguridad detectó una vulnerabilidad high en una dependencia transitiva de Express (qs). Lo resolvimos con npm audit fix y volvimos a escanear hasta quedar en 0 vulnerabilidades de producción: el ciclo DevSecOps de detectar → corregir → volver a escanear.
- Al servir el dashboard de monitoreo tuvimos que ajustar la Content Security Policy por ruta, porque la política estricta del resto de la app bloqueaba sus estilos y scripts.
- Coordinar el trabajo en equipo sobre un mismo repositorio: lo resolvimos con ramas feature/* integradas a main vía Pull Request revisado, para que el aporte de cada integrante quedara trazable.

## Cómo integra la solución DevOps, Cloud, monitoreo y seguridad

El resultado es un flujo de extremo a extremo: el código vive en Git; cada cambio dispara el pipeline (lint + pruebas + build + escaneo de seguridad); la Entrega Continua despliega en el ambiente Cloud definido como código. En operación, la aplicación emite logs estructurados, expone métricas en /metrics y en un dashboard, y aplica controles de seguridad. Las cuatro dimensiones (automatización, Cloud, monitoreo y seguridad) no son piezas separadas sino un mismo ciclo de vida del servicio.
