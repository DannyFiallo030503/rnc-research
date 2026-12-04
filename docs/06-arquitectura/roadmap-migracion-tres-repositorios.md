# Roadmap de migración del sitio web del RNC

## Estado al 4 de diciembre de 2026

La migración del explorador está integrada en `main` en los tres repositorios y funciona en el entorno local. Svelte 5 con TypeScript sirve `/consulta/` según [DEC-018](../07-decisiones/DEC-018-svelte-frontend-publico.md). Los filtros y la paginación conservan el documento. Django conserva la API, las exportaciones, las demás páginas públicas, la vista clásica y la administración. PostgreSQL se usa en el perfil administrativo de Compose. El perfil público lee los agregados de un montaje de solo lectura.

| Repositorio | Integración en `main` | Documentación |
| --- | --- | --- |
| Django | [PR #1](https://github.com/DannyFiallo030503/rnc-backend/pull/1), `6366b44` | [Migración](https://github.com/DannyFiallo030503/rnc-backend/blob/main/MIGRACION.md) |
| Svelte | [PR #1](https://github.com/DannyFiallo030503/rnc-frontend/pull/1), `6e76c7f` | [Paridad del explorador](https://github.com/DannyFiallo030503/rnc-frontend/blob/main/PARIDAD.md) |
| Docker | [PR #1](https://github.com/DannyFiallo030503/rnc-docker/pull/1), `b212166` | [Arranque y operación local](https://github.com/DannyFiallo030503/rnc-docker/blob/main/OPERACION-LOCAL.md) |

La validación local registró 68 pruebas de Django y 28 cotejos entre la vista clásica y Svelte en dos resoluciones. Chromium verificó, entre otros flujos, la dependencia provincia–municipio, las consultas sin recarga y las exportaciones. El ensayo offline usó un paquete ficticio para verificar reapertura, cálculo y rechazo fuera de cobertura. Compose arranca con `./levantar.sh` desde `rnc-docker`, según la estructura indicada en su guía de operación.

Quedan pendientes la aprobación de los paquetes offline y su validación con datos autorizados, el cotejo institucional, el entorno de despliegue y el corte de producción. La integración del código y las pruebas locales no cambian el alcance académico ni autorizan publicar datos reales.

## Inventario de partida al 1 de diciembre de 2026

- Origen: `rnc-web`, `main` en `bc62b08` al revisar. Hay un archivo local sin seguimiento que queda fuera del inventario versionado. Antes de iniciar, revisar la rama de integración actual y fijar el SHA completo que se tomará como base.
- Destinos: [rnc-backend](https://github.com/DannyFiallo030503/rnc-backend), [rnc-frontend](https://github.com/DannyFiallo030503/rnc-frontend) y [rnc-docker](https://github.com/DannyFiallo030503/rnc-docker). Consulta autenticada a GitHub: los tres son privados y tienen cero ramas. Quedan por configurar ramas, revisión, CI y permisos del registro de imágenes.
- Django ya separa configuración pública y administrativa. El perfil público usa BD dummy. El administrativo usa SQLite en archivo. La entrega actual incluye importación, cuentas y correo, publicación y lectura de agregados, exportaciones y traducciones.
- Rutas públicas a preservar: Inicio, `/el-rnc/`, `/nomencladores/`, `/consulta/` y los alias de consulta. Preservar los enlaces con filtros, idioma, errores de validación, tablas, paginación, gráficos y exportaciones. Mantener administración, cuentas y recuperación accesibles por su origen restringido.
- El paquete offline actual se descarga de forma automática y se guarda en IndexedDB. La documentación técnica del origen reporta unos 14,64 MiB para la versión entonces revisada. Es un dato histórico, sin nueva medición. El Web Worker ejecuta consultas locales y existe un renderizado offline propio.
- Hay automatizaciones de políticas del repositorio, pruebas y revisión de traducciones, además de perfiles PythonAnywhere y Windows portátil. Inventariar sus usuarios antes del corte. Mantener disponibles las entregas vigentes durante la transición.
- Se detectaron tres CSV versionados bajo `analytics/fixtures`, incluidos dos denominados sintéticos y uno de catálogo. Revisar origen, licencia y alcance antes de transferirlos. Esta revisión de nombres no certifica el contenido ni el historial Git.

Fuentes locales: `rnc-web/OFFLINE_CONSULTATION.md`, `README.md`, `VISUALIZATIONS.md`, `TRANSLATIONS.md`, `config/settings*.py`, `public_site/{public_urls,admin_urls}.py`, `deploy/` y `.github/`.

## Responsabilidad y frontera de despliegue

| Destino | Contenido y entregable |
| --- | --- |
| `rnc-backend` | Django, dominio estadístico, catálogos, cálculos, importación, auditoría, administración y publicación. Mantener las migraciones existentes. API pública de solo lectura sobre agregados aprobados. OpenAPI versionado, catálogo de errores y ejemplos sintéticos. Dockerfile del backend. |
| `rnc-frontend` | Portal público, componentes de consulta, rutas, internacionalización, configuración offline, Web Worker, service worker y adaptadores de datos. Svelte 5 con TypeScript. Evaluar SvelteKit estático si se adopta prerenderizado. Vue queda como referencia del piloto. Dockerfile de la interfaz. |
| `rnc-docker` | Compose, proxy, versiones compatibles de imágenes, configuración de ejemplo, guía de instalación y operación. Demo con datos sintéticos y perfil institucional con secretos, volúmenes, redes y permisos. Documentar despliegue con BD interna o servicio autorizado externo. |
| `rnc-research` | Fuentes, requisitos, decisiones, evidencias de validación y registro de cambios de alcance. |

La API pública y el frontend se sirven bajo un mismo origen público mediante el proxy. El origen administrativo queda restringido y fuera del alcance del service worker. Usar procesos Django con perfiles separados, credenciales distintas y montajes explícitos. Solo la administración accede a PostgreSQL y al almacenamiento privado. La API pública tiene acceso de solo lectura al repositorio de agregados aprobados. La administración conserva sus plantillas Django en la migración inicial. Su eventual migración de interfaz se evalúa aparte con roles, CSRF, recuperación de cuentas y auditoría cubiertos.

## Contratos que se fijan antes de separar el código

- API v1 propuesta: metadatos de publicación, capacidades de consulta, resultados y exportaciones, catálogo de paquetes offline. Especificar filtros admitidos, compatibilidad de gráficos, paginación, errores, valores suprimidos y ausentes, unidad estadística, denominadores, redondeo y versión. El cliente mantiene tipos generados o verificados desde el esquema. El despliegue fija una combinación de versiones compatibles.
- Definir identidad de publicación y contrato del manifiesto offline. Separar versión de la app, versión del esquema y versión del corte. Identificar dependencias, tamaños estimados e integridad de bloques. Usar activación transaccional y mantener una copia anterior compatible ante descargas incompletas. La migración desde la descarga automática requiere consentimiento nuevo. Una copia previa sin consentimiento registrado queda inactiva y su limpieza debe ser informada. La instalación y la descarga se autorizan por separado. Ver [DEC-017](../07-decisiones/DEC-017-descarga-offline-selectiva.md).
- La cobertura de bloques debe preservar supresión, conteos de personas distintas y denominadores. Evaluar inferencia combinando paquetes, consultas en línea y versiones previas. Hasta la validación de divulgación, usar fixtures sintéticos aprobados para el flujo técnico.
- El Compose de demo se diseña para arrancar con `docker compose up -d --wait` desde un clon con acceso al registro, Docker y Compose compatibles y puertos disponibles. Integrar servicio de migración de ejecución única y dependencias de salud. El perfil institucional requiere secretos externos, TLS, almacenamiento persistente, red privada, respaldos y restauración verificada. Las imágenes se fijan por versión inmutable o digest, con matriz de compatibilidad y procedimiento de actualización. [Docker Compose](https://docs.docker.com/reference/cli/docker/compose/up/)

## Fases y criterios de salida

| Fase | Trabajo | Evidencia exigida antes de avanzar |
| --- | --- | --- |
| **0. Fijar origen y alcance** | Congelar referencia de código, inventariar pantallas y rutas, registrar dependencias, licencias, flujos del panel, traducciones, PWA, exports, CI y despliegues vigentes. Acordar propietarios, registro y entornos. | SHA, tabla de paridad por funcionalidad, inventario de artefactos autorizados y verificación de secretos/datos en todos los archivos que vayan a subir. |
| **1. Ensayo de consulta y decisión frontend** | Extraer una consulta de lectura sobre el motor existente. Probar Svelte y Vue con la misma API, componentes gráficos equivalentes, mismo paquete sintético y mismo worker. Medir contra Django actual. | Mediciones reproducibles, compatibilidad de URL/idioma, prueba offline y evaluación de traspaso. Decisión registrada con mediciones. |
| **2. Backend y PostgreSQL** | Extraer Django por archivos revisados y conservar su historial de migraciones. Incorporar configuración PostgreSQL administrativa y compatibilidad temporal con la instancia anterior. Mantener la API pública sin acceso a BD privada. | Migración reproducible en destino aislado, comparación de integridad y flujos administrativos, respaldo y restauración ensayados, verificación de privilegios y de aislamiento público. |
| **3. Frontend y descarga selectiva** | Migrar por flujo: consulta, páginas públicas y nomencladores. Implementar elección de cobertura, dependencias, descarga, cancelación, eliminación y reconexión. Mantener paridad de resultados y acceso por enlaces anteriores. | Matriz de paridad completa. Pruebas de teclado, baja red, cierre y reapertura sin red, consulta nueva, copia antigua, descarga fallida, borrado, caché pública y tamaños reales. Revisar límites de cada formato de exportación. |
| **4. Despliegue integrado** | Publicar imágenes, fijar versiones en Compose, preparar demo sintética y ensayar la instalación institucional en entorno autorizado. Documentar observabilidad, migraciones, actualización y recuperación. | Arranque desde máquina limpia, comprobaciones de salud, flujos públicos y administrativos, restauración de BD/archivos y ensayo de vuelta a la versión anterior. |
| **5. Corte y traspaso** | Aprobar infraestructura y divulgación, programar ventana, respaldar, congelar escrituras administrativas, migrar, cotejar y conmutar tráfico. | Conformidad funcional, operativa y de divulgación según responsables. Una persona del equipo levanta la demo y añade un filtro siguiendo los README. Registrar el corte y archivar el origen solo después del período de estabilización. |

## Procedimiento y criterios de corte

1. Crear la primera rama de cada remoto desde un conjunto explícito de archivos revisados. Conservar trazabilidad al SHA original en cada README y mantener `rnc-web` como referencia histórica. Revisar secretos, datos clínicos, archivos ignorados, activos de terceros y cualquier historial que se pretenda publicar. Mantener fuera bases, volcados, cargas, catálogos de licencia pendiente y publicaciones sin aprobación.
2. Ensayar SQLite → PostgreSQL con datos sintéticos y las migraciones Django. Probar roles de runtime y migración por separado. Para una transferencia autorizada, preservar PK, UUID, relaciones, fechas, estados de publicación, usuarios, permisos y auditoría. Cotejar conteos por modelo y secuencias, referencias a archivos privados y agregados, y resultados de flujos. Mantener copias restaurables de SQLite, almacenamiento privado y publicaciones; coordinar la detención de escrituras. La validación de resultados reales se hará con fuente autorizada, en entorno aislado y sin publicar microdatos.
3. Mantener el origen público durante el corte cuando sea posible para preservar URL y almacenamiento del navegador. Si cambia, comunicar que la PWA y su almacenamiento pertenecen al origen anterior. Probar la actualización del service worker legado y retiro de cachés propias, junto con el flujo para seleccionar y descargar de nuevo.
4. Definir punto de no retorno antes de habilitar escrituras nuevas. Ante fallos antes de ese punto, volver a las imágenes y al tráfico anteriores con la fuente intacta. Después, toda vuelta requiere reconciliar o restaurar el estado conforme a la política acordada. Documentar responsables, RPO/RTO, verificación de restauración y retiro de credenciales antiguas.

## Matriz de validación del piloto

- **Rendimiento:** misma build de producción, navegador/dispositivo y perfil de red en las alternativas. Registrar bytes comprimidos de primera visita, tiempo hasta poder consultar, tráfico por filtro, tamaño descargado y guardado de una selección pequeña y una amplia, latencia del worker y fluidez de gráficos. Acordar presupuestos tras medir la línea base. Informar mediciones, dispositivo, configuración y repeticiones.
- **Consulta:** cotejar filtros y URL, personas/tumores, indicadores, tabla y gráficos, estado de carga, navegación y exportaciones. Hacerlo en línea y dentro de cobertura local. Usar pruebas sintéticas para el piloto técnico y datos autorizados solo para validación estadística según reglas del proyecto.
- **Consentimiento y resiliencia:** visita normal sin descarga de datos, instalación independiente, estimación previa, elección y borrado, reapertura sin red, consulta nunca visitada, interrupción, paquete incompatible, almacenamiento eliminado y revocación al reconectar. Verificar que rutas privadas y credenciales quedan fuera de caché.
- **Traspaso:** seguir desde cero la guía de Compose y añadir o modificar un filtro con el contrato documentado. Registrar tiempo, archivos tocados y dudas de quien realiza el recorrido.

## Dependencias pendientes

El responsable institucional debe validar alojamiento, dominios, red de administración, registro autorizado, respaldo, recuperación y acceso a datos reales. Se requiere la aprobación de divulgación para cada cobertura offline y el cotejo metodológico de resultados. Las pruebas y los ensayos de migración requieren una tarea autorizada y recursos aislados conforme a `CONCURRENCIA.md`. Las verificaciones locales observadas figuran en el estado de este documento.
