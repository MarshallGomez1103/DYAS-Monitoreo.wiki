# Taller de monitoreo y observabilidad

**Integrante:** Elioth Gomez

**Correo institucional:** eliothgomo@unisabana.edu.co

El taller permite observar una tienda con dos servicios, pedidos e inventario. A partir de métricas, logs y trazas se identifican cambios en el tráfico y se investigan fallas y demoras simuladas.

El material base del taller fue elaborado por el profesor César Augusto Vega Fernández y se distribuye bajo la licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es).

## Arquitectura

```mermaid
flowchart LR
    C[Cliente / k6] -->|Peticiones HTTP| P[Pedidos]
    P -->|Reserva de productos| I[Inventario]
    M[Prometheus] -->|Consulta métricas| P
    M -->|Consulta métricas| I
    G[Grafana] -->|Consulta métricas| M
    P -->|Trazas OTLP| J[Jaeger]
    I -->|Trazas OTLP| J
```

Pedidos recibe solicitudes y consulta a inventario para reservar productos. Prometheus consulta las métricas de los dos servicios y evalúa reglas de alerta. Grafana visualiza las métricas; Jaeger recibe las trazas de las peticiones. Los logs permiten consultar los detalles de eventos individuales y relacionarlos con una traza mediante su identificador.

## Ejecución de la aplicación

La ejecución de `mvn verify` en una imagen de Maven con Java 21 produjo 47 pruebas sin fallos, errores ni omitidas. JaCoCo indicó que se alcanzó el umbral configurado de cobertura de líneas del 80 %; la captura conservada no muestra el porcentaje exacto. Esta ejecución corresponde al código base de la imagen preparada.

El stack se levantó con Docker Compose. En Bazzite se ajustaron los montajes de archivos a `ro,z` para que los contenedores pudieran acceder a ellos con SELinux activo. Tras el ajuste, pedidos, inventario, Prometheus y Grafana alcanzaron el estado `healthy` y Jaeger quedó en ejecución.

En una prueba funcional se consultó un stock inicial de 50.000 teclados, se creó un pedido de dos unidades y la consulta posterior mostró 49.998. Los pedidos de un producto inexistente y de uno sin stock devolvieron 404 y 409, respectivamente.

## Métricas y consultas PromQL

Prometheus mostró los dos destinos de la tienda en estado **UP**, por lo que pudo consultar sus endpoints de métricas.

![Targets de la tienda en UP](imagenes/06-prometheus-targets-up.png)

Se generó tráfico con k6 durante 30 segundos a una tasa configurada de dos iteraciones por segundo. En esa ejecución se registraron 61 iteraciones y 174 solicitudes HTTP. Los 61 controles del script sobre el estado de la respuesta de pedidos se cumplieron; k6 marcó 13 de las 174 solicitudes como fallidas según su clasificación HTTP. Estas cifras describen esa ejecución concreta.

### 3. Peticiones por segundo

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

La consulta estima la tasa de peticiones por segundo por servicio, excluyendo las rutas de Actuator. La gráfica mostró un pico cercano a dos peticiones por segundo para cada servicio y luego un descenso a cero.

![Tasa por servicio](imagenes/11-promql-tasa-grafica-trafico.png)

### 5. Proporción de errores 5xx

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m])) / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

La consulta divide la tasa de respuestas 5xx entre la tasa total por servicio. Antes de simular errores devolvió `Empty query result`; ese resultado no es una medición numérica de cero. Una consulta histórica de Prometheus al 8 de noviembre de 2026 a las 05:54:40 UTC, durante la simulación, devolvió aproximadamente 30,45 % para inventario y 15 % para pedidos. La [respuesta JSON de Prometheus](imagenes/consulta-05-errores-055440z.json) conserva los valores sin redondear. El panel de Grafana y la regla de alerta también mostraron proporciones superiores al 5 %.

![Consulta sin series de errores](imagenes/13-promql-error-sin-series.png)

### 6. Latencia p95

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

Esta consulta estima el percentil 95 por servicio usando los intervalos del histograma. En la gráfica se ven las estimaciones durante los periodos con tráfico; son valores estimados para conjuntos de peticiones, no duraciones de una petición individual.

![Latencia p95](imagenes/12-promql-p95-grafica.png)

### 7. Pedidos por resultado

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

La consulta estima el aumento del contador de pedidos por resultado durante los últimos cinco minutos. El resultado puede ser decimal por la extrapolación de muestras de Prometheus y no equivale necesariamente al valor acumulado del contador.

![Pedidos por resultado](imagenes/07-promql-increase-pedidos.png)

## Dashboard en Grafana

El dashboard presenta las siguientes vistas:

- **Peticiones por segundo:** tasa de solicitudes atendidas por cada servicio.
- **Tasa de errores 5xx:** proporción de respuestas de error del servidor, con el umbral del 5 % como referencia.
- **Latencia p95:** estimación de la duración de las peticiones en el percentil 95.
- **Peticiones por endpoint y código de estado:** tráfico agrupado por servicio, operación, ruta y respuesta HTTP.
- **Pedidos por resultado:** aumento de pedidos confirmados, sin stock, de producto inexistente o con error de inventario.
- **Stock del inventario:** unidades disponibles para cada producto.
- **Memoria heap usada y uso de CPU:** recursos utilizados por cada proceso Java.

![Dashboard RED durante las fallas simuladas](imagenes/24-grafana-errores-simulados.png)

![Métricas de negocio y JVM](imagenes/15-grafana-negocio-jvm.png)

Se agregó el panel **Peticiones de inventario por ruta** al archivo `grafana/dashboards/tienda.json`. El panel usa la consulta indicada en la guía para agrupar la tasa de peticiones de inventario por URI. Una instancia temporal nueva de Grafana en el puerto 3001 cargó el dashboard y mostró el panel con datos de tráfico.

![Panel propio aprovisionado en una instancia nueva](imagenes/36-panel-aprovisionado-grafana-nuevo.png)

## Trazas distribuidas

La traza normal de `POST /api/pedidos` mostró tres spans: la atención de pedidos, la llamada HTTP saliente y la reserva atendida por inventario. La duración total visible fue de 4,6 ms.

![Traza normal con dos servicios](imagenes/17-jaeger-traza-normal.png)

Al configurar una latencia simulada de 800 ms en inventario se observó una traza de 804 ms. El span de inventario ocupó casi toda la duración visible, lo que es coherente con la demora introducida en ese servicio.

![Traza con latencia simulada](imagenes/29-jaeger-traza-lenta.png)

## Alertas

Con una tasa de error simulada de 0,3 en inventario y tráfico generado por k6, `TasaDeErroresAlta` pasó a **Pending** y luego a **Firing** para ambos servicios. La regla exige superar el 5 % de respuestas 5xx durante 30 segundos. En la captura de Firing se observaron aproximadamente 16,7 % en pedidos y 29,5 % en inventario.

![Alerta de errores pendiente](imagenes/22-alerta-errores-pending.png)

![Alerta de errores disparada](imagenes/23-alerta-errores-firing.png)

![Errores 5xx en Grafana](imagenes/24-grafana-errores-simulados.png)

Con 800 ms de latencia simulada, `LatenciaP95Alta` pasó a **Pending** y después a **Firing** para ambos servicios. El p95 estimado se aproximó a 0,8 segundos, por encima del umbral de 0,5 segundos durante el tiempo requerido.

![Alerta de latencia pendiente](imagenes/27-alerta-latencia-pending.png)

![Alerta de latencia disparada](imagenes/28-alerta-latencia-firing.png)

Al restablecer el simulador con `DELETE /api/fallas`, la respuesta indicó latencia y tasa de errores en cero. Posteriormente ambas alertas aparecieron inactivas.

![Alertas inactivas después de restablecer](imagenes/30-alertas-inactivas-recuperacion.png)

## Correlación entre métricas, logs y trazas

La métrica de errores mostró el aumento de respuestas 5xx. Para una petición de la simulación, los logs de pedidos e inventario compartieron el identificador `504f07c2dc7a367c7ad0ea7ce27bf191`. Inventario registró la falla simulada y pedidos registró que inventario respondió 500. El archivo [logs correlacionados](imagenes/26-logs-correlacion.txt) conserva las dos líneas; sus saltos se normalizaron para facilitar la lectura.

La traza del mismo identificador mostró tres spans entre pedidos e inventario, con indicadores de error.

![Traza de la petición fallida](imagenes/25-jaeger-traza-error-correlacion.png)

## Reflexión

Las alertas, las gráficas, los logs y las trazas se complementan. En una aplicación con muchas peticiones, las alertas y las gráficas permiten detectar cuándo aparece un problema y orientar la investigación hacia un intervalo relevante. Después, los logs y las trazas ayudan a seguir una petición concreta e investigar dónde falló. Si tuviera que priorizar una forma de empezar, elegiría las alertas y las gráficas porque permiten identificar el problema sin revisar cada petición individualmente.

Me parece útil revisar el p95 además del promedio porque el promedio puede ocultar que algunas peticiones tardan mucho más que la mayoría. El p95 permite observar un límite aproximado para el 95 % de las peticiones y detectar si una parte importante está respondiendo más lento de lo esperado. También entiendo que las peticiones que superan ese límite pueden tardar aún más, por lo que el p95 no representa el peor caso.

En los casos probados, las respuestas 404 y 409 corresponden a situaciones de negocio que la aplicación manejó: el producto no existía o no había stock suficiente. La alerta configurada se enfoca en la proporción de respuestas 5xx, porque estas permiten detectar fallas al atender solicitudes, como la falla simulada de inventario. Una tasa alta de errores no significa necesariamente que el servidor esté apagado: puede seguir respondiendo mientras algunas solicitudes fallan.

Si la llamada entre pedidos e inventario no propagara el contexto de la traza, las operaciones podrían aparecer como recorridos separados. Esto dificultaría encontrar qué parte de inventario corresponde a una petición específica de pedidos, especialmente cuando hay muchas solicitudes al mismo tiempo. Mantener el contexto permite relacionar los spans de ambos servicios y seguir la misma operación en Jaeger para investigar errores o demoras. En el taller se usa el `RestClient.Builder` configurado por Spring para propagar ese contexto; al usar `RestClient.create()` se perdería esa propagación automática.

Para Minecraft 2, me gustaría explorar un dashboard que presente métricas propias del juego y permita observar el objetivo de rendimiento del proyecto. Antes de definir cómo obtenerlas y mostrarlas, el equipo debe acordar con el profesor qué se desplegará y cómo se verificará el SLO de un juego de escritorio sin servidor. El taller de la tienda sirve como referencia para utilizar Prometheus y Grafana, pero sus métricas HTTP y resultados no representan por sí solos el rendimiento del juego.

Entiendo el monitoreo como una forma de observar continuamente el estado del sistema y recibir una alerta cuando aparece un problema. La observabilidad me ayuda a investigar con mayor detalle lo que ocurrió a partir de las señales disponibles, como métricas, logs y trazas. En el taller, Prometheus alertó sobre el aumento de errores y luego utilicé los logs y Jaeger para seguir una petición entre pedidos e inventario.

Para entender cómo se complementan, lo comparo con la salida de una persona de una prisión: una alerta puede avisar que alguien escapó, mientras que la información detallada permite investigar quién fue, cuándo y por dónde salió. Si solo se conservan los detalles sin detectar el evento, el problema podría pasar desapercibido; si solo existe la alerta, puede ser difícil entender lo sucedido. De forma similar, en el taller las distintas señales ayudaron a detectar e investigar la falla simulada.
