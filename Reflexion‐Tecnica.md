# Reflexión Técnica

## ¿Qué métrica fue más sensible y por qué?

La métrica más sensible fue **register_failed** (tasa de respuestas DUPLICATED).
A diferencia de la latencia p95 que se mantuvo dentro del SLO en todos los
escenarios, register_failed superó el umbral del 1% en absolutamente todos
los escenarios — llegando hasta el 54% en el Spike test.

Esto reveló un problema de diseño en el dataset de prueba que pasaría
desapercibido si solo se observara la latencia HTTP.

La segunda métrica más sensible fue la **latencia máxima** — mientras el p95
se mantuvo bajo control, el máximo llegó a 1,949ms bajo carga de 200 VUs,
indicando que un porcentaje pequeño de usuarios experimenta tiempos
inaceptables bajo alta concurrencia.

---

## ¿Cuál fue el principal cuello de botella y cómo lo mitigarías?

El principal cuello de botella fue la **base de datos H2 en memoria con
conexión única**. Bajo alta concurrencia, las peticiones se serializan
esperando acceso al recurso compartido, lo que explica:

- La degradación progresiva de latencia (+680% de baseline a load)
- Los picos de latencia máxima superiores a 1,900ms
- El comportamiento no lineal del throughput (escala poco a pesar
  de aumentar los VUs de 20 a 600)

**Mitigaciones propuestas:**
1. Configurar **HikariCP** con pool de mínimo 20 conexiones
2. Aumentar `server.tomcat.threads.max` a 400
3. Usar **PostgreSQL** en lugar de H2 para ambientes de staging
4. Implementar **caché** para verificaciones de duplicados frecuentes

---

## ¿Qué cambiarías del diseño para mejorar el rendimiento?

### 1. Dataset de prueba
Ampliar `persons.csv` de 5 a 10,000 filas con IDs únicos para
eliminar la alta tasa de DUPLICATED y obtener métricas más realistas.

### 2. Arquitectura del servidor
```
Actual:    Tomcat (1 hilo/req) → H2 (1 conexión)
Propuesta: Tomcat (pool 400) → HikariCP (pool 20) → PostgreSQL
```

### 3. Configuración de Spring Boot
```properties
server.tomcat.threads.max=400
server.tomcat.threads.min-spare=50
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
```

### 4. Circuit breaker
Implementar Resilience4j para rechazar peticiones cuando el sistema
está saturado en lugar de encolarlas indefinidamente.

---

## Aprendizajes del proyecto

1. **Las métricas p95 no cuentan toda la historia** — la latencia máxima
   reveló problemas que el percentil 95 ocultaba.

2. **El dataset de prueba es tan importante como el script** — un CSV de
   5 filas arruinó el check más importante del sistema.

3. **El throughput no escala linealmente** — pasar de 20 a 600 VUs
   solo aumentó el throughput un 16%, indicando saturación interna.

4. **k6 es una herramienta poderosa y fácil de versionar** — los scripts
   en JavaScript permiten definir múltiples escenarios en un solo archivo
   y activarlos con variables de entorno.

5. **Las pruebas de rendimiento deben ejecutarse en staging** — los
   resultados en máquina local no son representativos de producción.

---

## Conclusiones

El sistema de registro de votantes demostró ser **resiliente en términos
de disponibilidad HTTP** — nunca superó el 1% de errores HTTP en ningún
escenario, incluso bajo 600 usuarios concurrentes.

Sin embargo, presenta **problemas de escalabilidad de latencia** que
se harían críticos en producción con una base de datos real y mayor
carga. Las mejoras propuestas en configuración de pool de conexiones
y thread pool de Tomcat serían el primer paso para mejorar el rendimiento
bajo alta concurrencia.

## 🔗 Enlaces al código

- [register_person_k6.js](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/perf/scripts/register_person_k6.js)
- [defectos_rendimiento.md](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/defectos_rendimiento.md)
- [RegistryController.java](https://github.com/JHBOGameDev/pruebas-carga-rendimiento/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)