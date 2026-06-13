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

1. [[Tipos-de-Pruebas|Tipos de Pruebas]]
2. [[Modelos-de-Carga|Modelos de Carga]]
3. [[Plan-de-Pruebas-y-SLO|Plan de Pruebas y SLO]]
4. [[Ejecucion|Ejecución]]
5. [[Resultados|Resultados]]
6. [[Comparacion-de-Escenarios|Comparación de Escenarios]]
7. [[Defectos|Defectos]]
8. [[Reflexion-Tecnica|Reflexión Técnica]]
