# Airflow en Synology DS1522+ (32 GB RAM) --- Stack Simple y Estable

Este proyecto levanta **Apache Airflow 2.9.3** en un **Synology
DS1522+** usando Container Manager (Docker Compose), con una
arquitectura simple, robusta y adecuada para operación continua en un
NAS.

------------------------------------------------------------------------

## 📌 Especificación del Entorno

-   **NAS:** Synology DS1522+
-   **RAM instalada:** 32 GB
-   **Sistema:** DSM + Container Manager
-   **Executor:** LocalExecutor
-   **Base de datos:** PostgreSQL 15
-   **Puerto de acceso Airflow:** 8443
-   **Zona horaria:** America/Mexico_City

------------------------------------------------------------------------

## 🗂 Estructura de Carpetas

Ubicación recomendada:

/volume1/docker/airflow/

Contenido:

-   docker-compose.yaml
-   Readme.md
-   dags/
-   logs/
-   plugins/
-   volumes/
    -   postgres/

### Descripción

-   **dags/** → Workflows de Airflow
-   **logs/** → Logs persistentes
-   **plugins/** → Plugins personalizados
-   **volumes/postgres/** → Datos persistentes de PostgreSQL

------------------------------------------------------------------------

## 🚀 Servicios Incluidos

### 1️⃣ PostgreSQL

Contiene toda la metadata de Airflow:

-   Estado de tareas
-   Historial de ejecuciones
-   Usuarios
-   Variables
-   Connections
-   Scheduler state

Sin PostgreSQL, Airflow no funciona correctamente en producción.

------------------------------------------------------------------------

### 2️⃣ Airflow Webserver

-   Espera a PostgreSQL usando pg_isready
-   Ejecuta migraciones (airflow db migrate)
-   Crea usuario admin si no existe
-   Inicia interfaz web en puerto 8443

Acceso:

http://IP_DEL_NAS:8443

Credenciales por defecto:

-   Usuario: admin
-   Password: admin

------------------------------------------------------------------------

### 3️⃣ Airflow Scheduler

-   Espera a PostgreSQL
-   Inicia planificación automática de DAGs

------------------------------------------------------------------------

## 🔧 Instalación (Sin Terminal)

1.  Abrir Container Manager
2.  Ir a Proyecto → Crear
3.  Importar docker-compose.yaml
4.  Iniciar proyecto

------------------------------------------------------------------------

## 🧪 DAG de Prueba

Crear archivo:

/volume1/docker/airflow/dags/test_nas.py

Contenido:

``` python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def hello():
    print("Airflow funcionando en el NAS 🚀")

with DAG(
    dag_id="test_nas",
    start_date=datetime(2024, 1, 1),
    schedule="@daily",
    catchup=False,
) as dag:
    PythonOperator(task_id="say_hello", python_callable=hello)
```

Activar el DAG desde la UI y ejecutar manualmente.

------------------------------------------------------------------------

## 🛠 Mantenimiento

### Reset total (modo laboratorio)

1.  Detener proyecto
2.  Vaciar carpeta volumes/postgres/
3.  Iniciar proyecto nuevamente

⚠ Esto borra usuarios y metadata.

------------------------------------------------------------------------

## 🔐 Recomendaciones de Producción

-   Cambiar password admin
-   Configurar Reverse Proxy en DSM para HTTPS
-   Hacer backup periódico de volumes/postgres/
-   Restringir acceso por firewall a red local

------------------------------------------------------------------------

## 🧠 Arquitectura Resumida

Airflow = Motor de orquestación\
PostgreSQL = Memoria permanente\
NAS = Infraestructura 24/7

------------------------------------------------------------------------

## 📌 Notas Finales

Este stack está optimizado para:

-   ETL locales
-   Orquestación de pipelines
-   Automatización en red interna
-   Laboratorio de datos en NAS

Diseñado para ser estable, simple y mantenible sin acceso SSH.
