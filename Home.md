# Pruebas de Carga y Rendimiento

## Objetivo del proyecto

Evaluar el comportamiento del sistema bajo diferentes niveles de carga,
identificar cuellos de botella y proponer mejoras técnicas basadas en evidencia.

## SLO definidos

| Métrica | Objetivo |
|---------|----------|
| p95 latencia | ≤ 300 ms |
| p99 latencia | ≤ 800 ms |
| Error rate HTTP | < 1% |
| Throughput | ≥ 100 req/s |

## Escenarios ejecutados

| Escenario | VUs | Duración | Resultado |
|-----------|-----|----------|-----------|
| Baseline | 20 | 5 min | ✅ SLO cumplido |
| Load | 0→200 | 14 min | ✅ SLO cumplido |
| Stress | 200→600 | 10 min | ✅ SLO cumplido |
| Spike | 50→300→50 | 4 min | ✅ SLO cumplido |
| Regression | 20 | 5 min | ✅ SLO cumplido |

## Herramientas

- **k6 v2.0.0** — herramienta principal de carga
- **Spring Boot 2.7.18** — servidor bajo prueba
- **Java 21** — runtime
- **H2** — base de datos en memoria

## Repositorio

- Código: https://github.com/JHBOGameDev/pruebas-carga-rendimiento
- Scripts: `perf/scripts/`
- Resultados: `perf/results/`
- Defectos: `defectos_rendimiento.md`

## Páginas del Wiki

## Páginas del Wiki

## Páginas del Wiki

## Páginas del Wiki

1. [Tipos de Pruebas](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Tipos%E2%80%90de%E2%80%90Pruebas)
2. [Modelos de Carga](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Modelos%E2%80%90de%E2%80%90Carga)
3. [Plan de Pruebas y SLO](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Plan%E2%80%90de%E2%80%90Pruebas%E2%80%90y%E2%80%90SLO)
4. [Ejecución](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Ejecucion)
5. [Resultados](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Resultados)
6. [Comparación de Escenarios](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Comparacion%E2%80%90de%E2%80%90Escenarios)
7. [Defectos](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Defectos)
8. [Reflexión Técnica](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/wiki/Reflexion%E2%80%90Tecnica)
