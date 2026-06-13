# Comparación de Escenarios

## Tabla comparativa general

| Métrica | Baseline | Load | Stress | Spike | Regression |
|---------|----------|------|--------|-------|------------|
| VUs | 20 | 0→200 | 200→600 | 50→300 | 20 |
| Duración | 5 min | 14 min | 10 min | 4 min | 5 min |
| p95 latencia | 6.43 ms | 50.14 ms | 93.26 ms | 42.45 ms | 4.32 ms |
| Throughput | 5,735 req/s | 6,330 req/s | 6,628 req/s | 6,490 req/s | 8,173 req/s |
| Error HTTP | 0% | 0.0006% | 0.004% | 0% | 0% |
| Max latencia | 377 ms | 1,949 ms | 1,784 ms | 654 ms | 329 ms |
| Iteraciones | 1,720,796 | 5,317,392 | 3,977,135 | 1,557,738 | 2,452,209 |
| SLO p95 | ✅ | ✅ | ✅ | ✅ | ✅ |
| SLO error | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Degradación de latencia vs Baseline

| Escenario | p95 | vs Baseline | Variación |
|-----------|-----|-------------|-----------|
| Baseline | 6.43 ms | — | — |
| Regression | 4.32 ms | -1.11 ms | -33% ✅ |
| Spike | 42.45 ms | +36.02 ms | +560% |
| Load | 50.14 ms | +43.71 ms | +680% |
| Stress | 93.26 ms | +86.83 ms | +1,350% |

---

## Throughput vs Baseline

| Escenario | Throughput | vs Baseline | Variación |
|-----------|------------|-------------|-----------|
| Baseline | 5,735 req/s | — | — |
| Load | 6,330 req/s | +595 req/s | +10% ✅ |
| Spike | 6,490 req/s | +755 req/s | +13% ✅ |
| Stress | 6,628 req/s | +893 req/s | +16% ✅ |
| Regression | 8,173 req/s | +2,438 req/s | +43% ✅ |

---

## Hallazgos principales

### ✅ El sistema cumple todos los SLO bajo cualquier carga
Ningún escenario superó el límite de p95 < 300ms ni el error rate < 1%.
El sistema es sorprendentemente resistente en términos de HTTP.

### ⚠️ La latencia se degrada progresivamente con la carga
A mayor número de VUs, mayor latencia p95:
- 20 VUs → 6.43ms
- 200 VUs → 50.14ms (+680%)
- 600 VUs → 93.26ms (+1,350%)

### ⚠️ Picos de latencia máxima preocupantes
Bajo Load y Stress, la latencia máxima supera 1,700ms — indicando
que algunos usuarios experimentan tiempos de respuesta muy altos.

### ⚠️ DUPLICATED rate consistentemente alto
El dataset de solo 5 personas genera entre 19% y 54% de respuestas
DUPLICATED en todos los escenarios.

### ✅ Regression muestra mejor rendimiento que Baseline
El test de regresión (servidor recién reiniciado) muestra mejor
throughput (8,173 vs 5,735 req/s) — posible efecto de JIT warm-up.

---

## Cuello de botella identificado

El principal cuello de botella es la **BD H2 en memoria con conexión única**.
Bajo alta concurrencia las peticiones se serializan esperando acceso
al recurso compartido, lo que explica la degradación progresiva de latencia.

## 🔗 Enlaces al código

- [summary-baseline.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-baseline.json)
- [summary-load.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-load.json)
- [summary-stress.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-stress.json)