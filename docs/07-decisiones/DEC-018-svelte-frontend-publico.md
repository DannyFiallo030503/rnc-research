# DEC-018 — Svelte 5 y TypeScript para el frontend público

**Estado:** decisión técnica del proyecto aceptada por el responsable. `SRC-PRJ-047` → `EVD-758` → `DEC-018`. La identidad del equipo de mantenimiento futuro sigue abierta.

Adoptar Svelte 5 y TypeScript para migrar el portal público. Conservar Vue como referencia del piloto y concentrar la implementación en Svelte. Django conserva el backend y la interfaz administrativa durante la primera etapa. El piloto no decide la incorporación de SvelteKit. Evaluarlo si la migración requiere prerenderizado de páginas públicas y rutas estáticas.

La comparación en Chrome con cinco visitas frías y red limitada simulada registró 26 767 B y 1 393 ms hasta poder consultar en Svelte, frente a 36 445 B y 1 571 ms en Vue. Ambas variantes usaron la misma API, worker y Chart.js. La primera visualización tuvo tráfico y tiempos similares. La prueba de descarga territorial mostró un ahorro del 93,8 % sobre el período completo en ambas variantes. Sustento: `rnc-docker` en `d76930e`, README y scripts de verificación y medición. Fue un piloto sintético, sin ensayo de instalación en dispositivos físicos ni validación institucional de los datos.

Para el traspaso, documentar cómo añadir un filtro desde OpenAPI hasta la interfaz y el worker. Conservar un comando reproducible de compilación y despliegue, el contrato de datos versionado y el procedimiento de actualización offline. Validar en Svelte la instalación en móvil físico, la descarga de varios períodos y la cobertura autorizada. Mantener los criterios de consentimiento de [DEC-017](DEC-017-descarga-offline-selectiva.md).
