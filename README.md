# Invoice Scraping Engine

### **0.1. Tu nombre completo:** 
Mario Javier Cuevas

### **0.2. Nombre del proyecto:** 
AI Resume Agent - Chatbot de Portfolio Profesional

#### **0.3. Descripción breve**
Servicio backend encargado de la descarga automatizada de comprobantes (invoices) desde múltiples proveedores mediante scrappers específicos, orquestados como tareas asíncronas utilizando Celery.  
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
- Usuarios operativos del sistema principal
- Sistemas externos consumidores del pipeline de procesamiento

---

#### **1.2. Funcionalidades principales**

##### 📥 Scrappers por proveedor
- Cada proveedor tiene un scrapper independiente
- Lógica específica por portal / API
- Soporte para múltiples fuentes heterogéneas

##### ⚙️ Orquestación con Celery
- Ejecución asincrónica
- Tarea principal que dispara múltiples scrappers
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
- Orquestación de scrappers
- Ejecución distribuida

##### 🔗 Scrappers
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
`/api/v1/scrappers`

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

#### Endpoint 2: Ejecutar scrapper individual

**POST** /run

#### Request
```json
{  "provider_id": 1}
```

#### Endpoint 3: Ejecutar todos los scrappers

**POST** `/run-all`



### 5. Historias de Usuario

🔜 Placeholder – definir posteriormente
