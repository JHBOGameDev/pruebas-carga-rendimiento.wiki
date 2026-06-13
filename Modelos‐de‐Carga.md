# Modelos de Carga

## Conceptos fundamentales

### Usuarios Virtuales (VUs)
Representan usuarios concurrentes que ejecutan el script simultáneamente.
Cada VU ejecuta iteraciones en un loop continuo durante la duración del test.

### Req/s (RPS — Requests per Second)
Mide cuántas peticiones por segundo procesa el sistema.
Útil para APIs donde la tasa de llegada es más relevante que los usuarios concurrentes.

---

## Modelo Closed vs Open

| Aspecto | Closed Model | Open Model |
|---------|-------------|------------|
| Control | Número de VUs | Tasa de llegada (RPS) |
| Comportamiento | VU espera respuesta antes de enviar siguiente | Peticiones llegan independientemente |
| Uso en este proyecto | ✅ Usado (VUs constantes/rampa) | ❌ No usado |
| Cuándo usar | Sistemas con usuarios concurrentes | APIs con tráfico independiente |

En este proyecto se usó el **modelo Closed** — k6 controla el número
de VUs activos en cada momento según los stages definidos.

---

## Patrones de carga usados

### Constant VUs (Baseline y Regression)
```
VUs
20 |████████████████████|
   0         tiempo        5m
```
Carga constante — ideal para establecer línea base.

### Ramping VUs (Load)
```
VUs
200|        |████████████|
   |       /|            |\
  0|______/ |            | \____
   0    2m  4m          14m  16m
```
Rampa gradual — simula crecimiento orgánico de usuarios.

### Ramping VUs (Stress)
```
VUs
600|              |██████|
   |             /|      |\
200|____________/ |      | \____
   0           5m 8m    10m
```
Inicio alto con pico extremo — busca el punto de quiebre.

### Ramping VUs (Spike)
```
VUs
300|   |█|
   |  / \ 
 50|_/   \___|
   0  1m  3m  4m
```
Pico abrupto y recuperación — evalúa resiliencia.

---

## Thresholds definidos

```javascript
thresholds: {
  http_req_failed: ['rate<0.01'],              // <1% fallos HTTP
  'http_req_duration{status:200}': [
    'p(95)<300',                               // p95 < 300ms
    'p(99)<800'                                // p99 < 800ms
  ],
  register_failed: ['rate<0.01'],              // <1% fallos de validación
}
```

## 🔗 Enlaces al código

- [register_person_k6.js](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/scripts/register_person_k6.js)
- [persons.csv](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/data/persons.csv)