# Guía práctica 3 — De Kafka y Spark a Looker Studio

**Tema:** Persistencia, procesamiento NRT, indicadores y visualización de datos sísmicos · **Dificultad:** intermedia-alta · **Modalidad:** práctica guiada.

## Propósito y resultados de aprendizaje

Continuar el trabajo de la Guía práctica 2, sin cambiar la infraestructura: **API USGS → productor Python → Kafka → Spark Structured Streaming → archivos JSON → Spark analítico → CSV/JSON → Google Sheets → Looker Studio**.

Al finalizar, el estudiante podrá almacenar eventos, observar microbatches NRT, identificar y controlar duplicados por `id_evento` en un corte analítico, calcular indicadores mediante Spark y exportar resultados. La publicación en Sheets y Looker Studio es una etapa documentada, no una nueva prueba de infraestructura. **La actualización de Sheets es manual: no se trata de un dashboard en tiempo real.**

## Antes de comenzar

Se requiere haber completado las Guías 0 y 2. Se utiliza el entorno existente: Ubuntu (por ejemplo, AWS EC2), contenedores `kafka` y `spark-master`, Kafka 3.9.0/ZooKeeper y Spark 2.4.0/Scala 2.11/Java 8. El conector Spark–Kafka es `org.apache.spark:spark-sql-kafka-0-10_2.11:2.4.0`. El productor `productor_usgs.py` corre en el anfitrión; los programas Spark corren en `spark-master`. Se necesita una cuenta de Google.

**Personalización:** reemplazar `ID` por un identificador exclusivo sin espacios en todos los nombres de carpetas, rutas de salida y checkpoints. En los ejemplos de código, las cadenas que contienen `_ID` deben editarse antes de ejecutar. Si se comparte el broker, utilizar un tópico individual y establecer `KAFKA_TOPIC` en los scripts. **No reutilizar el checkpoint de la Guía 2.** Las rutas `/tmp` del contenedor no sobreviven necesariamente a su recreación: copiar los resultados al anfitrión antes de eliminarlo.

## Preparación del entorno Python — ¿por qué utilizamos un entorno virtual?

En esta práctica, el **productor Python** consulta la API USGS mediante `requests` y publica los eventos en Kafka mediante `kafka-python`. Estas bibliotecas no forman parte de la biblioteca estándar de Python y deben estar disponibles en el entorno desde el que se ejecuta el productor.

Un **entorno virtual** (`venv`) permite instalar las dependencias de un proyecto de forma aislada, sin modificar los paquetes del Python del sistema ni afectar otros proyectos. También facilita reproducir el laboratorio, ya que sus dependencias pueden documentarse. **No sustituye a Docker**: los contenedores proporcionan Kafka y Spark, mientras que el entorno virtual administra las bibliotecas del productor que se ejecuta en Ubuntu.

**¿Por qué fuera del repositorio Hadoop?** La carpeta clonada puede tener permisos de escritura restringidos y un entorno virtual contiene archivos locales que no deben incorporarse al fork. Por eso utilizaremos una carpeta del directorio personal. **No es necesario utilizar `sudo` para instalar estas bibliotecas.**

**Paso 1. Crear el entorno virtual en Ubuntu (una sola vez):**

```bash
cd ~
python3 -m venv ~/kafka-lab-venv
```

Si Ubuntu indica que falta el módulo `venv`, solicitar al docente la habilitación de `python3-venv` antes de continuar; no instalar paquetes del sistema sin autorización.

**Paso 2. Activarlo e instalar las dependencias:**

```bash
source ~/kafka-lab-venv/bin/activate
python -m pip install requests kafka-python
```

**Paso 3. Comprobar que el entorno está preparado:**

```bash
python -c "import requests, kafka; print('Entorno Python preparado correctamente')"
```

**Resultado esperado:** aparece el mensaje `Entorno Python preparado correctamente` y el prompt puede mostrar `(kafka-lab-venv)`.

**Paso 4. Volver al directorio del proyecto sin desactivar el entorno:**

```bash
cd ~/ruta/al/directorio/Hadoop
```

Reemplazar la ruta de ejemplo por la ubicación real del repositorio. En una nueva terminal será necesario volver a ejecutar `source ~/kafka-lab-venv/bin/activate`. Para salir del entorno, utilizar `deactivate`.

**Nota sobre Docker:** en algunos computadores Ubuntu, como el del docente, los comandos Docker requieren `sudo` (por ejemplo, `sudo docker ps`). En instancias donde el usuario tenga permisos Docker, se ejecutan sin `sudo`. **No utilizar `sudo` para `pip` ni para crear el entorno virtual.**

**Comprobación previa de servicios:** si Kafka y Spark ya están activos, no ejecutar nuevamente `docker compose up -d` ni crear redes duplicadas. Comprobar primero con `docker ps` y reutilizar los contenedores existentes.

## Ejercicio 1 — Recuperar el flujo API → Kafka

**Objetivo:** comprobar que funciona el trabajo anterior.

**Paso 1.** En el anfitrión, revisar contenedores:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}'
```

**Paso 2.** Comprobar el tópico (si se usa uno individual, sustituir `sismos_usgs`):

```bash
docker exec kafka bash -lc 'kafka-topics --bootstrap-server localhost:9092 --describe --topic sismos_usgs'
```

**Paso 3.** Desde el anfitrión, con el entorno virtual activado según el apartado anterior y el tópico configurado de manera consistente con Spark:

```bash
python3 productor_usgs.py
```

**Resultado esperado:** el productor publica eventos en el tópico y confirma sus particiones y offsets.

**Consignas:** registrar cantidad publicada y una confirmación partición/offset. Explicar por qué publicar nuevamente el mismo feed puede generar mensajes repetidos. Si no hay sismos disponibles, registrar ese resultado sin inventar eventos.

## Ejercicio 2 — Persistir eventos procesados en archivos JSON

**Objetivo:** reemplazar la salida de consola de la Guía 2 por una salida JSON con checkpoint propio.

**Paso 1.** Crear en el anfitrión `sismos_exportar_json.py`:

```python
import os
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, from_json
from pyspark.sql.types import StructType, StructField, StringType, DoubleType, LongType

BROKER = os.getenv("KAFKA_BOOTSTRAP_SPARK", "kafka:9092")
TOPICO = os.getenv("KAFKA_TOPIC", "sismos_usgs")
SALIDA = "/tmp/sismos_eventos_ID"
CHECKPOINT = "/tmp/checkpoint_export_ID"

spark = (SparkSession.builder.master("local[1]")
         .appName("USGS_Exportacion_ID").getOrCreate())
spark.sparkContext.setLogLevel("ERROR")
esquema = StructType([
    StructField("id_evento", StringType()),
    StructField("magnitud", DoubleType()),
    StructField("ubicacion", StringType()),
    StructField("fecha_evento", LongType()),
    StructField("longitud", DoubleType()),
    StructField("latitud", DoubleType()),
    StructField("profundidad_km", DoubleType())
])
entrada = (spark.readStream.format("kafka")
    .option("kafka.bootstrap.servers", BROKER)
    .option("subscribe", TOPICO)
    .option("startingOffsets", "earliest").load())
sismos = (entrada.select(from_json(col("value").cast("string"), esquema)
           .alias("sismo")).select("sismo.*"))
validos = sismos.filter(col("id_evento").isNotNull() & (col("magnitud") >= 2.0))
consulta = (validos.writeStream.format("json").outputMode("append")
    .option("path", SALIDA)
    .option("checkpointLocation", CHECKPOINT).start())
try:
    consulta.awaitTermination()
finally:
    if consulta.isActive:
        consulta.stop()
    spark.stop()
```

**Paso 2.** Copiar el archivo y ejecutar desde el anfitrión:

```bash
docker cp sismos_exportar_json.py spark-master:/tmp/sismos_exportar_json.py
docker exec -it spark-master bash -lc '
/spark/bin/spark-submit --master "local[1]" \
  --packages org.apache.spark:spark-sql-kafka-0-10_2.11:2.4.0 \
  /tmp/sismos_exportar_json.py'
```

**Paso 3.** En una segunda terminal del anfitrión, activar el mismo entorno virtual y ejecutar nuevamente `python3 productor_usgs.py`. Esperar a que Spark procese los mensajes y detener la consulta con **Ctrl+C**. La primera terminal queda ocupada por `spark-submit` mientras el streaming está activo.

**Paso 4.** Comprobar los archivos:

```bash
docker exec spark-master bash -lc 'find /tmp/sismos_eventos_ID -name "part-*.json" | head'
```

**Consignas:** identificar el directorio de resultados y el checkpoint; explicar su diferencia. Los `part-*.json` contienen JSON por línea. Un checkpoint registra el progreso de la consulta, pero **no elimina eventos de negocio duplicados**. Si no hay eventos de magnitud ≥ 2.0, documentar la ausencia y repetir la consulta cuando la fuente entregue datos apropiados.

## Ejercicio 3 — Calcular indicadores y controlar duplicados en Spark

**Objetivo:** calcular un corte analítico a partir de los JSON guardados. Esta etapa es **batch**, aunque la captura anterior fue streaming.

**Paso 1.** Crear en el anfitrión `sismos_indicadores.py`:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, avg, count, max as max_, when, lit

ORIGEN = "/tmp/sismos_eventos_ID"
DESTINO = "/tmp/sismos_analitica_ID"
spark = (SparkSession.builder.master("local[1]")
         .appName("USGS_Indicadores_ID").getOrCreate())
spark.sparkContext.setLogLevel("ERROR")

registros = spark.read.json(ORIGEN)
validos = registros.filter(col("id_evento").isNotNull() & (col("magnitud") >= 2.0))
# Simplificación pedagógica: conserva una fila por ID, sin priorizar revisiones.
unicos = validos.dropDuplicates(["id_evento"])
indicadores = unicos.agg(
    count("id_evento").alias("total_sismos"),
    avg("magnitud").alias("magnitud_promedio"),
    max_("magnitud").alias("magnitud_maxima"))

rangos = (unicos.withColumn("rango_magnitud",
    when(col("magnitud") < 3, lit("2.0-2.9"))
    .when(col("magnitud") < 4, lit("3.0-3.9"))
    .when(col("magnitud") < 5, lit("4.0-4.9"))
    .otherwise(lit("5.0 o mas")))
    .groupBy("rango_magnitud")
    .agg(count("id_evento").alias("cantidad_sismos")))

print("=== INDICADORES ===")
indicadores.show(truncate=False)
print("=== DISTRIBUCION ===")
rangos.orderBy("rango_magnitud").show(truncate=False)
print("Registros validos:", validos.count())
print("Eventos unicos:", unicos.count())

(indicadores.coalesce(1).write.mode("overwrite")
 .option("header", "true").csv(DESTINO + "/indicadores_csv"))
(indicadores.coalesce(1).write.mode("overwrite")
 .json(DESTINO + "/indicadores_json"))
(rangos.coalesce(1).write.mode("overwrite")
 .option("header", "true").csv(DESTINO + "/rangos_csv"))
(rangos.coalesce(1).write.mode("overwrite")
 .json(DESTINO + "/rangos_json"))
spark.stop()
```

**Paso 2.** Copiar y ejecutar:

```bash
docker cp sismos_indicadores.py spark-master:/tmp/sismos_indicadores.py
docker exec -it spark-master bash -lc '
/spark/bin/spark-submit --master "local[1]" /tmp/sismos_indicadores.py'
```

**Paso 3.** Registrar total de eventos únicos, magnitud promedio, magnitud máxima y cantidad por rango. Verificar que la suma de los rangos coincida con el total.

**Consignas:** explicar la diferencia entre registros válidos y eventos únicos. Advertir que `dropDuplicates` **no garantiza seleccionar la versión más reciente** de un sismo cuando USGS actualiza su magnitud. La deduplicación se aplica **en el análisis batch**, no en la captura streaming; por tanto, los archivos JSON originales pueden contener varios registros del mismo `id_evento`. Esta limitación debe quedar documentada.

## Ejercicio complementario — Verificar el comportamiento NRT y la actualización de eventos

**Objetivo:** diferenciar la recepción continua de eventos, el procesamiento por microbatches y el cálculo posterior de indicadores, sin modificar la infraestructura ni agregar servicios.

**Paso 1.** Conservar abierta la consulta de Structured Streaming del Ejercicio 2. En otra terminal, publicar una nueva ejecución del productor USGS. Observar si aparecen nuevos archivos `part-*.json` y registrar la hora de publicación y de observación. La aparición de datos depende del feed y del filtro de magnitud.

**Paso 2.** Revisar si un mismo `id_evento` aparece más de una vez en los archivos acumulados. La repetición puede deberse a nuevas consultas al feed o a actualizaciones de un evento; **no debe confundirse automáticamente con una falla de Kafka**.

**Paso 3.** Detener la consulta de Spark con **Ctrl+C**, volver a ejecutarla **con el mismo checkpoint** y publicar otro conjunto de eventos. Comprobar si procesa mensajes nuevos sin volver a leer deliberadamente todos los offsets anteriores. No eliminar el checkpoint para simular recuperación: hacerlo cambia la prueba.

**Paso 4.** Volver a ejecutar el análisis batch del Ejercicio 3 una vez detenida la captura. Contrastar los resultados con los obtenidos antes de los nuevos mensajes.

**Consignas:** explicar por qué Kafka puede conservar varias versiones de un evento, qué registra el checkpoint, por qué Spark Structured Streaming opera mediante microbatches en esta configuración y por qué los indicadores batch no se actualizan automáticamente mientras solo corre la consulta de captura. **No se exige medir latencia exacta ni garantizar cambios en el feed USGS.**

**Importante:** una prueba con eventos repetidos o actualizados permite observar el flujo, pero no demuestra por sí sola garantías de procesamiento exactamente una vez de extremo a extremo.

## Ejercicio 4 — Exportar los resultados al anfitrión

**Objetivo:** conservar JSON y CSV fuera del contenedor.

```bash
mkdir -p ~/laboratorio_sismos_ID
docker cp spark-master:/tmp/sismos_analitica_ID/. ~/laboratorio_sismos_ID/
find ~/laboratorio_sismos_ID -type f | sort
head -n 5 ~/laboratorio_sismos_ID/indicadores_csv/part-*.csv
head -n 10 ~/laboratorio_sismos_ID/rangos_csv/part-*.csv
```

**Consignas:** comprobar encabezados, valores y existencia de archivos `part-*.json`. Explicar por qué los archivos en `/tmp` del contenedor no deben considerarse almacenamiento durable.

## Ejercicio 5 — Publicar los indicadores en Google Sheets (continuidad documentada)

**Objetivo:** preparar una fuente de datos tabular para Looker Studio.

**Paso 1.** Crear una hoja de cálculo llamada `USGS_Kafka_Spark_ID`.

**Paso 2.** Importar el archivo `part-*.csv` de `indicadores_csv` en una pestaña **Indicadores**. Debe contener `total_sismos`, `magnitud_promedio` y `magnitud_maxima`.

**Paso 3.** Importar el archivo `part-*.csv` de `rangos_csv` en una pestaña **Rangos**. Debe contener `rango_magnitud` y `cantidad_sismos`.

**Paso 4.** Comprobar que los campos numéricos se importaron como números. Revisar separador decimal y configuración regional cuando corresponda. Registrar fecha y hora del corte.

**Consignas:** comparar cada valor con Spark. Explicar por qué el cálculo debe realizarse en Spark y no reconstruirse manualmente en Sheets.

## Ejercicio 6 — Construir un dashboard en Looker Studio (continuidad documentada)

**Objetivo:** visualizar los indicadores calculados.

**Paso 1.** Abrir https://lookerstudio.google.com/ y crear un informe en blanco.

**Paso 2.** Añadir Google Sheets como fuente de datos y seleccionar `USGS_Kafka_Spark_ID`, pestaña **Indicadores**.

**Paso 3.** Incorporar **tres tarjetas**: total de sismos, magnitud promedio y magnitud máxima. Revisar los tipos numéricos y la agregación de cada métrica.

**Paso 4.** Añadir una segunda fuente de Google Sheets, pestaña **Rangos**. Incorporar un gráfico de barras con dimensión `rango_magnitud` y métrica `cantidad_sismos`.

**Paso 5.** Incorporar título, etiquetas y la nota: «Fuente: USGS. Procesamiento: Kafka y Spark. Datos correspondientes a un corte manual; no representan monitoreo en tiempo real». Añadir fecha/hora del corte.

**Consignas:** explicar qué sucede si Kafka recibe nuevos mensajes y Sheets no se actualiza. Diferenciar NRT del refresco del dashboard.

## Ejercicio 7 — Validar el procesamiento técnico y documentar la presentación

**Objetivo:** contrastar los datos publicados en Kafka, los resultados de Spark y los archivos exportados. Sheets y Looker Studio pueden verificarse documentalmente; no es necesario repetir pruebas de conexión o infraestructura.

| Comprobación | Valor observado | Observación |
|---|---|---|
| Registros válidos en Spark | | |
| Eventos únicos en Spark | | |
| Archivos JSON de streaming generados | | |
| CSV/JSON exportados al anfitrión | | |
| Suma de eventos por rangos | | |
| Magnitud promedio en Spark y CSV exportado | | |
| Magnitud máxima en Spark y CSV exportado | | |
| Recuperación con el mismo checkpoint | | |

**Preguntas de cierre:** (1) ¿qué función cumple cada componente de la arquitectura? (2) ¿por qué puede repetirse `id_evento` en Kafka? (3) ¿qué resuelve y qué no resuelve `dropDuplicates`? (4) ¿qué diferencia existe entre captura NRT, cálculo batch y actualización manual de un dashboard? (5) ¿qué automatizaría en una solución productiva?

## Evidencias

1. Estado del tópico y confirmación de publicación del productor.
2. Ejecución de Structured Streaming y archivos JSON generados.
3. Observación de nuevos mensajes NRT, reinicio con el mismo checkpoint y explicación de duplicados (cuando existan eventos disponibles).
4. Indicadores calculados por Spark y comparación entre registros válidos y únicos.
5. Archivos JSON y CSV recuperados en el anfitrión.
6. Tabla de validación técnica y respuestas a las preguntas de cierre.
7. **Continuidad documental:** indicar cómo se importan los CSV a Sheets y se presentan en Looker Studio. No se exige repetir pruebas de esas plataformas.

**Criterio de logro:** completar y explicar el flujo técnico API → Kafka → Spark Structured Streaming → JSON → Spark batch → JSON/CSV, con indicadores reproducibles, recuperación documentada, deduplicación explícita y cifras consistentes. La extensión Sheets → Looker Studio se mantiene documentada, sin nueva validación de infraestructura.

## Diagnóstico breve de incidencias

| Síntoma | Causa probable | Acción |
|---|---|---|
| No hay archivos JSON con datos | No se publicaron eventos o ninguno cumple el filtro | Revisar productor, tópico y magnitudes; no inventar registros |
| Error al leer JSON | Directorio vacío o ruta incorrecta | Verificar `find /tmp/sismos_eventos_ID` |
| No se leen mensajes antiguos | Checkpoint ya utilizado | Emplear checkpoint exclusivo para esta consulta; no borrar uno ajeno |
| Kafka inaccesible desde Spark | Red o broker anunciado | Revisar conectividad de Guía 0 |
| Resultados desaparecen | Recreación del contenedor | Copiar al anfitrión antes de recrear; en producción usar volúmenes |
| Sheets interpreta números como texto | Configuración regional | Corregir importación y tipos |
| Looker muestra valores distintos | Fuente, agregación o corte incorrecto | Contrastar con salida Spark y ambas pestañas |

## Continuidad

Esta práctica **no reemplaza** la Guía 2: agrega persistencia JSON, observación NRT, recuperación con checkpoint, cálculo analítico por lote y una continuidad documentada de publicación manual. Como profundización futura se podrá automatizar la transferencia a Sheets y aplicar una política de selección de la versión más reciente de cada evento USGS.
