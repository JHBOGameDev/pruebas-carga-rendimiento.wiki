# Registro de Defectos de Rendimiento

## Resumen

| ID | Escenario | Resultado Esperado | Resultado Obtenido | Estado | Prioridad |
|----|-----------|-------------------|-------------------|--------|-----------|
| PERF-01 | Todos | register_failed < 1% | 19-54% DUPLICATED | Abierto | Alta |
| PERF-02 | Load | p95 similar a baseline | p95 +680% (50ms) | Abierto | Media |
| PERF-03 | Load/Stress | max < 800ms | max = 1,949ms | Abierto | Alta |

---

## PERF-01 — Dataset insuficiente genera alta tasa de DUPLICATED

- **Capa afectada:** Datos de prueba / Aplicación
- **Escenario:** Baseline, Load, Stress, Spike, Regression
- **SLO definido:** register_failed < 1%
- **Resultado esperado:** Registros VALID en más del 99% de iteraciones
- **Resultado obtenido:** DUPLICATED rate entre 19% y 54% según escenario

### Evidencia
```
Baseline:   register_failed rate = 0.44 (44%)
Load:       register_failed rate = 0.31 (31%)
Stress:     register_failed rate = 0.19 (19%)
Spike:      register_failed rate = 0.54 (54%)
Regression: register_failed rate = 0.52 (52%)
```

### Causa probable
El dataset `persons.csv` tiene solo 5 personas. Con 20-600 VUs
ejecutando millones de iteraciones, los IDs se agotan rápidamente
y el sistema devuelve DUPLICATED en lugar de VALID.

### Propuesta de mejora
Ampliar el dataset a mínimo 10,000 filas con IDs únicos para
evitar colisiones bajo carga alta.

### Estado
Abierto ⚠️ — **Prioridad Alta**

---

## PERF-02 — Degradación de latencia del 680% bajo carga de 200 VUs

- **Capa afectada:** Aplicación / Servidor
- **Escenario:** Load Test (0→200 VUs)
- **SLO definido:** p95 < 300ms
- **Resultado esperado:** Latencia similar al baseline
- **Resultado obtenido:** p95 = 50.14ms (+680% vs baseline de 6.43ms)

### Evidencia
```
Baseline p95: 6.43ms
Load p95:     50.14ms
Incremento:   +680%
```

### Causa probable
Servidor Spring Boot usa H2 en memoria con conexión única.
Bajo alta concurrencia las peticiones se encolan esperando
acceso al recurso compartido.

### Propuesta de mejora
- Configurar pool de conexiones HikariCP
- Aumentar thread pool de Tomcat (`server.tomcat.threads.max=400`)
- Evaluar BD más robusta para ambientes de staging

### Estado
Abierto ⚠️ — **Prioridad Media**

---

## PERF-03 — Picos de latencia máxima superiores a 1,900ms

- **Capa afectada:** Servidor de aplicación / JVM
- **Escenario:** Load (max=1,949ms), Stress (max=1,784ms)
- **SLO definido:** p99 < 800ms
- **Resultado esperado:** Latencia máxima controlada
- **Resultado obtenido:** max = 1,949ms en Load, 1,784ms en Stress

### Evidencia
```
Load:   http_req_duration max = 1,949.7ms
Stress: http_req_duration max = 1,784.9ms
```

### Causa probable
Contención de hilos en Tomcat bajo alta concurrencia.
Configuración por defecto de max-threads=200 insuficiente
para 200-600 usuarios concurrentes.

### Propuesta de mejora
- Configurar `server.tomcat.threads.max=400` en `application.properties`
- Agregar circuit breaker para rechazar peticiones cuando la cola
  supere un umbral definido
- Implementar timeout explícito en el controlador

### Estado
Abierto ⚠️ — **Prioridad Alta**

---

## 🔗 Enlaces al código

- [defectos_rendimiento.md](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/defectos_rendimiento.md)
- [RegistryController.java](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)
- [persons.csv](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/data/persons.csv)