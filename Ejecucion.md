# Ejecución de Pruebas

## 1. Levantar el servidor

```powershell
cd registraduria
mvn spring-boot:run
```

Esperar hasta ver:
```
Tomcat started on port(s): 8080 (http)
```

## 2. Ejecutar escenarios

Abrir una segunda terminal en la raíz del proyecto:

```powershell
# Baseline — 20 VUs, 5 minutos
k6 run perf/scripts/register_person_k6.js --env SCENARIO=baseline --env BASE_URL=http://localhost:8080

# Load — 0→200 VUs, 14 minutos
k6 run perf/scripts/register_person_k6.js --env SCENARIO=load --env BASE_URL=http://localhost:8080

# Stress — 200→600 VUs, 10 minutos
k6 run perf/scripts/register_person_k6.js --env SCENARIO=stress --env BASE_URL=http://localhost:8080

# Spike — 50→300→50 VUs, 4 minutos
k6 run perf/scripts/register_person_k6.js --env SCENARIO=spike --env BASE_URL=http://localhost:8080

# Regression — 20 VUs, 5 minutos
k6 run perf/scripts/register_person_k6.js --env SCENARIO=regression --env BASE_URL=http://localhost:8080
```

## 3. Resultados automáticos

Los resultados se guardan automáticamente en `perf/results/`:

```
perf/results/
├── summary-baseline.json
├── summary-load.json
├── summary-stress.json
├── summary-spike.json
└── summary-regression.json
```

## 4. Variables de entorno disponibles

| Variable | Default | Descripción |
|----------|---------|-------------|
| `BASE_URL` | `http://localhost:8080` | URL del servidor |
| `SCENARIO` | `baseline` | Escenario a ejecutar |
| `DATA_FILE` | `perf/data/persons.csv` | Dataset CSV |
| `TIMEOUT_MS` | `2000` | Timeout HTTP en ms |

## 5. Solución de problemas

**Puerto 8080 en uso:**
```powershell
netstat -ano | findstr :8080
taskkill /PID <numero> /F
```

**k6 no reconocido:**
```powershell
# Cerrar y reabrir la terminal
k6 version
```

## 🔗 Enlaces al código

- [register_person_k6.js](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/scripts/register_person_k6.js)
- [github-actions.yml](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/ci/github-actions.yml)