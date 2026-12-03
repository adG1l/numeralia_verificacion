# Diseño de Arquitectura: Pipeline Automatizado de Numeralia

## 1. Visión General y Propósito

Este documento define la arquitectura técnica y el flujo operativo para la **generación automatizada de reportes de numeralia** a partir de múltiples fuentes de datos. 

El sistema combina:
- Un **motor de procesamiento local** (`MiniServer` / `Mini/Sync`) basado en **Python y Jupyter**, encargado de extraer, limpiar, transformar y consolidar información desde fuentes locales y remotas (Google Sheets, MySQL, archivos XLS/CSV, lago de datos remoto, etc.).
- Un **servicio intermedio con salida a internet** (`Servicio...` / `Numeralias`), encargado de recibir, publicar o exponer los datos procesados mediante peticiones de red.
- Una **capa de visualización y analítica** construida sobre **Metabase** (y módulos asociados como `Inspecciones` y `Resultados`), capaz de consultar tanto los datos consolidados como las fuentes de origen del proceso Jupyter para presentar información en distintas capas de detalle.

---

## 2. Bloques Identificados en el Esquema Físico

A partir del croquis de arquitectura, se identifican los siguientes componentes y flujos clave:

| Bloque / Componente | Rol en la Arquitectura | Ubicación / Alcance |
| :--- | :--- | :--- |
| **Fuentes Externas / Remotas** (`Nube / Local`, lago de datos remoto, Google Sheets, MySQL, XLS, CSV) | Proveedores de datos crudos operacionales, analíticos o documentales. | Red local, nube y servidor remoto (lago de datos). |
| **Mini/Dag** ( Motor Python + Jupyter + Orquestador) | Ejecuta notebooks/scripts de Jupyter para ingesta, validación, transformación y orquestación del flujo de datos. | Servidor Local. |
| **DB Local** | Almacenamiento local intermedio o de respaldo/caché para trazabilidad, auditoría o consultas rápidas. | Servidor Local. |
| **Mini/Sync** | Punto de consolidación/salida del procesamiento local hacia el transporte o publicación de datos. | Servidor Local. |
| **Servicio (`Servicio...`)** | Capa de transporte/API con salida a internet que recibe peticiones desde el entorno local y comunica con el servicio de numeralias. | Servidor intermedio / Red con salida a internet. |
| **Numeralias** | Servicio/módulo de publicación y gestión de indicadores y tablas de numeralia listas para consumo. | Servidor con salida a internet / Capa de servicio. |
| **Metabase** | Plataforma de BI y visualización multicapa conectada a las fuentes de datos y a la información generada por Jupyter. | Capa de analítica y visualización. |
| **Inspecciones** | Capa o módulo de revisión, auditoría o validación de calidad/consistencia de los datos o registros inspeccionados. | Capa analítica / Operativa. |
| **Resultados** | Capa final de presentación, tableros ejecutivos y reportes consolidados de la numeralia. | Capa de consumo final. |

---

## 3. Diagrama General de Arquitectura (Mermaid)

```mermaid
flowchart TB
    subgraph SRC["Fuentes de Datos (Data Sources)"]
        GS["Google Sheets"]
        MY["Base de Datos MySQL"]
        FL["Archivos XLS / CSV"]
        DL["Servidor Remoto / Lago de Datos"]
        NL["Nube / Local"]
    end

    subgraph LOCAL["Entorno Local"]
        MD["Mini/Dag\n(Motor Python + Jupyter / Posada)"]
        DBL[("JSON")]
        MS["Mini/Sync\n(Consolidación / Salida)"]
        TG["Envio de PDF por telegram"]
    end

    subgraph NET["Servidor con Salida a producción"]
        SRV["Servicio de Transporte / API\n(Peticiones HTTP/HTTPS)"]
        NUM["Servicio Numeralias\n(Agregación por medio de Metabase)"]
    end

    subgraph BI["Capa de Visualización y Analítica"]
        MB["Metabase\n(Visualización Multicapa)"]
        INS["Inspecciones\n(Validación / Detalle)"]
        RES[("Resultados\n(Reportes / Tableros Finales)")]
    end

    GS --> MD
    MY --> MD
    FL --> MD
    DL --> MD
    NL --> MD

    MD --> DBL
    MD --> MS
    MD --> TG
    MS -->|"Peticiones (API / Webhook)"| SRV
    SRV --> NUM

    NUM --> MB
    DBL -.->|"Acceso directo a origen"| MB
    MY -.->|"Consulta directa opcional a origen"| MB

    MB --> INS
    INS --> RES
    MB --> RES
```

---

## 4. Flujo End-to-End del Pipeline Automatizado

### 4.1 Diagrama de Secuencia del Proceso

```mermaid
sequenceDiagram
    autonumber
    actor Sched as Disparador / DAG
    participant MD as Mini/Dag (Python + Jupyter)
    participant DS as Data Sources (GSheets, MySQL, XLS/CSV, Lago Remoto)
    participant DBL as DB Local
    participant MS as Mini/Sync
    participant SRV as Servicio (Salida a Internet)
    participant NUM as Numeralias
    participant MB as Metabase (Inspecciones / Resultados)

    Sched->>MD: Inicia ejecución
    MD->>DS: Extrae datos (API GSheets, SQL MySQL, lectura XLS/CSV, conector Lago)
    DS-->>MD: Retorna datasets crudos
    MD->>MD: Limpia, normaliza y calcula métricas de numeralia (Jupyter/Python)
    MD->>DBL: Persiste datos intermedios / trazabilidad local
    MD->>MS: Envía JSON consolidado de numeralia
    MS->>SRV: Envía a través de  servicio de petición
    SRV->>NUM: Registra y actualiza datasets / métricas de Numeralias
    MB->>NUM: Consulta datos publicados de numeralia
    opt Consulta complementaria a orígenes
        MB->>DBL: Consulta datos locales / intermedios del proceso
        MB->>DS: Consulta fuentes compatibles (ej. MySQL) según capa
    end
    MB-->>MB: Agrega capas de visualización de (Inspecciones y Resultados)
```

---

## 5. Diseño por Capas y Componentes

### 5.1 Motor de Procesamiento Local (`Mini/Dag` + `Mini/Sync` + `DB Local`)
- **Ejecución de Jupyter / Python:** Los notebooks o scripts parametrizados corren en `Mini/Dag` de forma programada o bajo demanda, encapsulando conectores para cada fuente (`gspread`/Google Sheets API, `SQLAlchemy`/`pymysql`, `pandas`/`openpyxl` para XLS/CSV, y conectores de red/almacenamiento para el lago de datos remoto).
- **Estandarización y Validación:** Antes de enviar información fuera del entorno local, se validan esquemas, tipos de datos, fechas, nulos y reglas de negocio, guardando estados o respaldos en `DB Local` para facilitar depuración y reintentos.
- **Salida hacia Transporte (`Mini/Sync`):** Agrupa los payloads o lotes resultantes listos para ser transmitidos al servicio externo.

### 5.2 Servicio con Salida a Internet y Módulo `Numeralias`
- **Transporte Seguro:** `Mini/Sync` envía peticiones (p. ej., `POST`/`PUT` vía HTTPS) hacia el `Servicio` alojado en otro servidor con salida a internet, utilizando autenticación (tokens/API keys), control de reintentos y registro de respuestas.
- **Procesamiento en `Numeralias`:** El servicio `Numeralias` recibe las cargas, versiona o actualiza los conjuntos de datos de numeralia y los deja disponibles para consumo analítico y operativo.

### 5.3 Visualización Multicapa en Metabase (`Inspecciones` y `Resultados`)
Metabase actúa como punto de acceso unificado para explorar la información en distintas capas de profundidad:
1. **Capa de Origen / Intermedia:** Conexión directa a fuentes compatibles (como `DB Local` o bases relacionales de origen) para auditar de dónde provienen los datos procesados por Jupyter.
2. **Capa de Numeralia Consolidada:** Consumo de las tablas o vistas generadas a través de `Numeralias` para métricas agregadas y comparativos.
3. **Capa de `Inspecciones` y `Resultados`:**
   - **Inspecciones:** Permite revisar registros puntuales, anomalías, estatus de revisión o controles de calidad derivados de la numeralia.
   - **Resultados:** Presenta los indicadores finales, resúmenes y vistas ejecutivas listas para toma de decisiones y compartición.

---

## 6. Diagrama de Capas en Metabase

```mermaid
flowchart LR
    subgraph CAPAS["Visualización Multicapa en Metabase"]
        C1["Capa 1: Origen\n(DB Local / Fuentes compatibles)"]
        C2["Capa 2: Numeralia Base\n(Datos servidos vía Numeralias)"]
        C3["Capa 3: Inspecciones\n(Revisión detallada / Auditoría)"]
        C4["Capa 4: Resultados\n(Tableros y Reportes Finales)"]
    end

    C1 -->|"Trazabilidad y conciliación"| C2
    C2 -->|"Drill-down / Revisión"| C3
    C2 -->|"Agregación ejecutiva"| C4
    C3 -->|"Hallazgos validados"| C4
```

---

## 7. Consideraciones Operativas y de Seguridad

- **Conectividad y Red:** Asegurar que `Mini/Dag` y `Mini/Sync` tengan acceso de red controlado hacia las fuentes locales/remotas y permiso saliente hacia el `Servicio` con salida a internet.
- **Idempotencia y Reintentos:** Diseñar las cargas hacia `Numeralias` de modo que reejecuciones de un mismo periodo o lote no generen duplicados inesperados.
- **Observabilidad:** Registrar logs de ejecución de Jupyter, códigos de respuesta de las peticiones hacia el servicio externo y marcas de tiempo de actualización visibles en los tableros de Metabase.
- **Gobernanza y Permisos:** Segmentar accesos en Metabase según la capa (por ejemplo, restringir vistas crudas o de `Inspecciones` a perfiles operativos y exponer `Resultados` a audiencias más amplias).

---

## 8. Estructura del proyecto


```text
numeralia_verificacion/
├── .venv/                         # Entorno virtual (ignorado en Git)
├── data/                          # Insumos / catálogos (solo muestras ligeras o no sensibles; ignorar pesados/PII)
├── docs/                          # Documentación y diseño (ej. numeralia.md)
├── notebooks/                     # Exploración y pruebas (ej. numeralia_verificacion_jalisco.ipynb)
├── out/                           # Salidas generadas (ej. numeralia_resultados.json; usualmente ignorado o en releases)
├── schemas/                       # Esquemas JSON/validación y plantillas/reportes HTML o assets
├── src/                           # Código Python modularizado (ideal para llamar desde un DAG)
├── .env                           # Variables/credenciales locales (ignorado en Git)
├── .env.example                   # Plantilla de variables sin secretos (sí se sube)
├── .gitignore                     # Reglas de exclusión para Git
├── README.md                      # Documentación principal del repositorio (inicio rápido y estructura)
└── requirements.txt               # Dependencias fijadas de Python del entorno virtual
```