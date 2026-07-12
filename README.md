# Invoice Scraping Engine

### **0.1. Tu nombre completo:** 
Mario Javier Cuevas

### **0.2. Nombre del proyecto:** 
AI Resume Agent - Chatbot de Portfolio Profesional

#### **0.3. Descripción breve**
Servicio backend encargado de la descarga automatizada de comprobantes (invoices) desde múltiples proveedores mediante scrapers específicos, orquestados como tareas asíncronas utilizando Celery.  
Una vez descargados, los documentos son almacenados en S3 y enviados a un servicio externo de procesamiento mediante API REST.

### **0.4. URL del proyecto:**
(Pendiente)

### 0.5. URL o archivo comprimido del repositorio
**Repositorio Backend**: `https://github.com/mario-cuevas/lidr-ai4devs-mjc`  

---

### Índice
- [Ficha del proyecto](#0-ficha-del-proyecto)
- [Descripción general del producto](#1-descripción-general-del-producto)
- [Arquitectura del sistema](#2-arquitectura-del-sistema)
- [Modelo de datos](#3-modelo-de-datos)
- [Especificación de la API](#4-especificación-de-la-api)
- [Historias de usuario](#5-historias-de-usuario)
- [Tickets de trabajo](#6-tickets-de-trabajo)
- [Pull requests](#7-pull-requests)

---

### 1. Descripción general del producto

#### **1.1. Objetivo**

Centralizar y automatizar la descarga de comprobantes desde distintos proveedores, garantizando:

- Ejecución asincrónica y escalable
- Integración con procesamiento downstream existente
- Visibilidad del estado de ejecución en el frontend

#### **Qué problema resuelve**
- Eliminación de tareas manuales de descarga de invoices
- Homogeneización de múltiples fuentes de proveedores heterogéneos
- Trazabilidad centralizada de ejecuciones

#### **Usuarios**
- Usuarios operativos de un sistema de computo de gastos por clientes ya existente y en funcionamiento, donde actualmente el procesamiento se realiza de manera manual. 


---

#### **1.2. Funcionalidades principales**

##### 📥 Scrapers y parsers por proveedor
- Cada proveedor tiene un scraper y un parser independientes
- Lógica específica por portal / API y mapeo al contrato de API
- Las fuentes de facturas externas pueden ser CSV, PDFs y APIs

#### Scrapers vs Parsers

- **Scraper:** componente encargado de obtener el dato crudo desde la fuente (descarga de PDF, lectura de CSV/JSONL, llamadas a APIs externas) y de persistir el raw (por ejemplo, en S3). No realiza mapeos finales de campos.
- **Parser:** componente que procesa el raw entregado por el scraper, extrae y normaliza los campos según el contrato de API del sistema principal (validación de formatos, mapeo campo-a-campo, generación del payload final).
- **Separación de responsabilidades:** mantener scrapers y parsers como piezas desacopladas permite re-procesar archivos ya descargados (re-run del parser) sin volver a descargar, y facilita pruebas aisladas de extracción y de mapeo.
- **Recomendación operativa:** los scrapers deben subir el raw con metadatos (checksum, origen, timestamp) y encolar trabajos de parsing; los parsers deben validar frente al JSON Schema del contrato y emitir resultados trazables.

##### ⚙️ Orquestación con Celery
- Ejecución asincrónica
- Tarea principal que dispara múltiples scrapers
- Soporte para ejecución individual o masiva

##### ☁️ Almacenamiento en S3
- Persistencia de invoices descargados
- Desacoplamiento entre scraping y procesamiento

##### 🔄 Integración con servicio de procesamiento
- Envío vía API REST
- Pipeline desacoplado

##### 📊 Consulta de estado
- Estado por ejecución
- Integración con frontend existente

---

### 2. Arquitectura del Sistema

#### **2.1. Diagrama de arquitectura**

Ver diagrama en [docs/diagramas/ARCHITECTURE.md](docs/diagramas/ARCHITECTURE.md).

---

#### **2.2. Stack tecnológico**

##### Backend
- Django
- Celery
- Redis (broker)

##### Base de datos
- PostgreSQL

##### Almacenamiento
- AWS S3

##### Infraestructura
- DigitalOcean (Docker / Droplets)

##### Integraciones
- API REST externa para procesamiento de invoices

---

#### **2.3. Componentes principales**

##### 🧠 Django API
- Exposición de endpoints
- Gestión de proveedores y ejecuciones
- Persistencia de estados

##### ⚙️ Celery
- Orquestación de scrapers
- Ejecución distribuida

##### 🔗 scrapers
- Implementaciones específicas por proveedor
- Encapsulación de lógica de scraping

##### 🗄️ PostgreSQL
- Estados de ejecución
- Configuración de proveedores

##### ☁️ S3
- Almacenamiento de archivos descargados

---

### 3. Modelo de Datos

#### **Entidades principales**

##### Provider
- id
- name
- config (credenciales, endpoints, etc.)
- active

##### ScraperExecution
- id
- provider_id
- status (pending, running, success, failed)
- started_at
- finished_at
- error_message

##### Invoice
- id
- provider_id
- file_path (S3)
- processed (boolean)
- created_at

---

#### **Estados de ejecución**

- `pending`
- `running`
- `success`
- `failed`

---

### 4. Especificación de la API

#### **Base URL**
`/api/v1/scrapers`

---

#### **Endpoint 1: Consultar estado**

**GET** `/executions`

##### Response
```json
[
  {
    "id": 1,
    "provider": "Provider A",
    "status": "running",
    "started_at": "2026-06-01T10:00:00Z"
  }
]
```

#### Endpoint 2: Ejecutar scraper individual

**POST** /run

#### Request
```json
{  "provider_id": 1}
```

#### Endpoint 3: Ejecutar todos los scrapers

**POST** `/run-all`



### 5. Historias de Usuario

A continuación tres historias de usuario (alcance: implementar al menos un scraper por tipo: PDF, CSV/JSONL y API). Todas orientadas a scrapear invoices y mapear los datos exactamente según el contrato de API del sistema principal.

- **Fuente: PDF (invoices)**
  - **Historia:** Como analista, quiero un scraper que descargue PDFs de invoices, extraiga texto y metadatos y los normalice según el contrato de API del sistema principal para su ingestión automática.
  - **Criterios de aceptación:**
    - Extrae y normaliza los campos obligatorios del contrato (por ejemplo: `invoice_id`, `amount`, `currency`, `issue_date`, `due_date`, `vendor{name, vat}`, `line_items[{description, qty, unit_price, total}]`, `status`).
    - Detecta si el PDF es un escaneo y marca la necesidad de OCR; si aplica, realiza OCR y valida la calidad mínima de extracción.
    - Conserva metadatos del archivo (checksum, fecha de creación) y sube el PDF a S3.
    - Registra errores de parsing y produce un archivo de reporte con ejemplos de PDFs que fallaron.

- **Fuente: CSV / JSONL (invoices)**
  - **Historia:** Como ingeniero de datos, quiero un scraper que procese archivos CSV o JSONL con invoices y transforme cada registro al esquema del contrato de API para permitir ingestión por lotes.
  - **Criterios de aceptación:**
    - Mapea columnas/atributos al esquema esperado (soporta mapeo configurable de nombres de campo).
    - Detecta y reporta filas/entradas malformadas sin interrumpir el procesamiento del lote.
    - Genera un resumen al final del lote: total, procesados, con errores, y exporta un CSV/JSONL de errores.
    - Permite procesamiento por lotes y resume throughput (registros/s).

- **Fuente: API externa (invoices)**
  - **Historia:** Como integrador, quiero un scraper que consulte APIs externas que exponen invoices y normalice la respuesta al contrato de API interno para poder enviarlos al flujo de procesamiento.
  - **Criterios de aceptación:**
    - Consume endpoints de ejemplo y mapea la respuesta a los campos del contrato interno.
    - Implementa paginación, reintentos con backoff exponencial y manejo de límites de tasa.
    - Soporta autenticación por API Key y OAuth2 (incluye renovación automática de tokens cuando aplique).
    - Registra métricas de ingestión (latencia, éxitos, fallos) y ofrece logs trazables por invoice.

**Criterios transversales (todos los scrapers):**

- Emitir logs con trazabilidad (origen, timestamp, checksum del raw).
- Producir payloads que validen frente al JSON Schema del contrato de API del sistema principal.
- Incluir tests unitarios para mapeos y tests de integración que simulen la ingestión (mocks del endpoint de destino).
- Documentar el mapeo campo a campo en el repositorio y añadir ejemplos de payloads de prueba.

_Acción requerida:_ por favor proporciona el contrato de API (JSON Schema o lista de campos obligatorios/opcionales) para completar el mapeo exacto y añadir ejemplos de payloads esperados.
