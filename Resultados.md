# Resultados de Pruebas

## Baseline — 20 VUs, 5 minutos

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latencia | 6.43 ms | ≤ 300 ms | ✅ |
| Throughput | 5,735 req/s | ≥ 100 req/s | ✅ |
| Error HTTP | 0% | < 1% | ✅ |
| Iteraciones | 1,720,796 | — | — |
| Max latencia | 377 ms | — | — |
| DUPLICATED rate | 44.4% | — | ⚠️ Defecto |

<img width="494" height="44" alt="image" src="https://github.com/user-attachments/assets/f8eab5bb-92b5-4eb8-9a3d-3c770307260b" />

---

## Load — 0→200 VUs, 14 minutos

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latencia | 50.14 ms | ≤ 300 ms | ✅ |
| Throughput | 6,330 req/s | ≥ 100 req/s | ✅ |
| Error HTTP | 0.0006% | < 1% | ✅ |
| Iteraciones | 5,317,392 | — | — |
| Max latencia | 1,949 ms | — | ⚠️ |
| DUPLICATED rate | 31.7% | — | ⚠️ Defecto |

<img width="642" height="48" alt="image" src="https://github.com/user-attachments/assets/805612d4-f662-45ad-b853-76e374a4269c" />

---

## Stress — 200→600 VUs, 10 minutos

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latencia | 93.26 ms | ≤ 300 ms | ✅ |
| Throughput | 6,628 req/s | ≥ 100 req/s | ✅ |
| Error HTTP | 0.004% | < 1% | ✅ |
| Iteraciones | 3,977,135 | — | — |
| Max latencia | 1,784 ms | — | ⚠️ |
| DUPLICATED rate | 19.4% | — | ⚠️ Defecto |

<img width="651" height="51" alt="image" src="https://github.com/user-attachments/assets/c3f28f81-bd0f-4401-9c75-742174f9cc1d" />

---

## Spike — 50→300→50 VUs, 4 minutos

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latencia | 42.45 ms | ≤ 300 ms | ✅ |
| Throughput | 6,490 req/s | ≥ 100 req/s | ✅ |
| Error HTTP | 0% | < 1% | ✅ |
| Iteraciones | 1,557,738 | — | — |
| Max latencia | 654 ms | — | — |
| DUPLICATED rate | 54% | — | ⚠️ Defecto |

<img width="635" height="44" alt="image" src="https://github.com/user-attachments/assets/8df0a452-30bf-476f-befa-73e033e48f41" />

---

## Regression — 20 VUs, 5 minutos

| Métrica | Valor | SLO | Estado |
|---------|-------|-----|--------|
| p95 latencia | 4.32 ms | ≤ 300 ms | ✅ |
| Throughput | 8,173 req/s | ≥ 100 req/s | ✅ |
| Error HTTP | 0% | < 1% | ✅ |
| Iteraciones | 2,452,209 | — | — |
| Max latencia | 329 ms | — | — |
| DUPLICATED rate | 52.8% | — | ⚠️ Defecto |

<img width="621" height="48" alt="image" src="https://github.com/user-attachments/assets/43df5ca6-32d3-4d5f-a178-9c33f28197fc" />

---

## Artefactos generados

| Escenario | Archivo |
|-----------|---------|
| Baseline | [summary-baseline.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-baseline.json) |
| Load | [summary-load.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-load.json) |
| Stress | [summary-stress.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-stress.json) |
| Spike | [summary-spike.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-spike.json) |
| Regression | [summary-regression.json](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/results/summary-regression.json) |

## 🔗 Enlaces al código

- [register_person_k6.js](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/scripts/register_person_k6.js)