# Tipos de Pruebas de Rendimiento

## Clasificación de pruebas ejecutadas

### 🔵 Baseline
Establece la línea base del sistema sin optimizaciones.
Permite comparar el comportamiento antes y después de cambios.

| Parámetro | Valor |
|-----------|-------|
| VUs | 20 (constante) |
| Duración | 5 minutos |
| Objetivo | Medir p95, throughput y error rate en condiciones normales |

---

### 🟢 Load (Carga)
Verifica el comportamiento bajo niveles esperados de demanda.

| Parámetro | Valor |
|-----------|-------|
| VUs | 0 → 200 (rampa 2 min) → sostenido 10 min → 0 |
| Duración | 14 minutos |
| Objetivo | Validar SLO bajo carga nominal del sistema |

---

### 🔴 Stress (Estrés)
Empuja el sistema más allá de su capacidad para identificar el punto de falla.

| Parámetro | Valor |
|-----------|-------|
| VUs | 200 → 600 (5 min) → sostenido 3 min → 0 |
| Duración | 10 minutos |
| Objetivo | Encontrar el punto de quiebre y degradación |

---

### 🟡 Spike (Picos)
Aplica aumentos bruscos de tráfico para evaluar elasticidad y resiliencia.

| Parámetro | Valor |
|-----------|-------|
| VUs | 50 → 300 (1 min) → 50 (2 min) → 0 |
| Duración | 4 minutos |
| Objetivo | Medir recuperación ante picos abruptos de tráfico |

---

### 🟣 Regression (Regresión)
Ejecución corta para comparar builds antes y después de cambios.

| Parámetro | Valor |
|-----------|-------|
| VUs | 20 (constante) |
| Duración | 5 minutos |
| Objetivo | Detectar degradación de rendimiento entre versiones |

---

## Comparación de tipos

| Tipo | VUs | Duración | ¿Qué detecta? |
|------|-----|----------|----------------|
| Baseline | 20 | 5 min | Línea base de referencia |
| Load | 0→200 | 14 min | Comportamiento bajo carga esperada |
| Stress | 200→600 | 10 min | Punto de quiebre |
| Spike | 50→300 | 4 min | Resiliencia ante picos |
| Regression | 20 | 5 min | Degradación entre versiones |

## 🔗 Enlaces al código

- [register_person_k6.js](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/scripts/register_person_k6.js)