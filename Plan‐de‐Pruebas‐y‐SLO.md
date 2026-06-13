# Plan de Pruebas y SLO

## Sistema bajo prueba

- **Aplicación:** Sistema de registro de votantes
- **Endpoint:** `POST /register`
- **Tecnología:** Spring Boot 2.7.18, Java 21, H2 en memoria
- **Ambiente:** Local (Windows 11, máquina del desarrollador)

## Body de la petición

```json
{
  "name": "Ana",
  "id": 100,
  "age": 30,
  "gender": "FEMALE",
  "alive": true
}
```

## Respuestas posibles

| Respuesta | Condición |
|-----------|-----------|
| `VALID` | Persona válida, registrada exitosamente |
| `DUPLICATED` | ID ya registrado |
| `UNDERAGE` | Edad menor a 18 años |
| `DEAD` | alive = false |
| `INVALID` | ID negativo |

---

## SLO definidos

| Métrica | Objetivo | Justificación |
|---------|----------|---------------|
| p95 latencia | ≤ 300 ms | Tiempo de respuesta aceptable para APIs REST |
| p99 latencia | ≤ 800 ms | Límite máximo para casos extremos |
| Error rate HTTP | < 1% | Disponibilidad mínima del 99% |
| Throughput | ≥ 100 req/s | Capacidad mínima esperada |

---

## Escenarios planificados

| Escenario | Modelo | VUs | Duración | SLO aplicable |
|-----------|--------|-----|----------|---------------|
| Baseline | Constant | 20 | 5 min | p95 < 300ms, error < 1% |
| Load | Ramping | 0→200 | 14 min | p95 < 300ms, error < 1% |
| Stress | Ramping | 200→600 | 10 min | p95 < 300ms, error < 1% |
| Spike | Ramping | 50→300→50 | 4 min | p95 < 300ms, error < 1% |
| Regression | Constant | 20 | 5 min | p95 < 300ms, error < 1% |

---

## Dataset de prueba

Archivo: `perf/data/persons.csv`

```csv
id,name,age,gender,alive
101,Juan,28,MALE,true
102,María,31,FEMALE,true
103,Carlos,25,MALE,true
104,Sofia,27,FEMALE,true
105,Andrés,35,MALE,true
```

**Limitación identificada:** Solo 5 personas — genera alta tasa de
DUPLICATED bajo carga (ver Defecto PERF-01).

---

## Riesgos identificados

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Dataset pequeño | Alta tasa DUPLICATED | Ampliar a 10,000 filas |
| H2 en memoria | Baja concurrencia real | Usar BD persistente en staging |
| Ambiente local | Resultados no reproducibles en producción | Ejecutar en servidor dedicado |
| Thread pool por defecto | Saturación bajo alta carga | Configurar max-threads |

## 🔗 Enlaces al código

- [register_person_k6.js](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/scripts/register_person_k6.js)
- [persons.csv](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/data/persons.csv)
- [RegistryController.java](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)