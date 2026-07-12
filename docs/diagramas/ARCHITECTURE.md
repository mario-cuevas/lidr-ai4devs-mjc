# Arquitectura

## Diagrama de arquitectura

```mermaid
flowchart LR
  FE[Frontend existente]

  subgraph IE[Invoice engine]
    A[API de Invoice engine]
    H[Scheduler diario por vendor (horario a definir)]
    B[Task Builder por vendor]
    C[Cola de tareas]
    D[Executor de tareas]
    E[Scraper por vendor]
    F[Parser por vendor]
    G[Publicador de invoices JSON]
    DB[(PostgreSQL - historial de ejecuciones)]

    H --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    D --> DB
    A --> DB
  end

  subgraph EXT[Fuentes externas por vendor]
    V1[Vendor A]
    V2[Vendor B]
    V3[Vendor N]
  end

  S3[(Bucket S3 - Invoices raw)]

  subgraph ACT[Solución actual (bloque único)]
    APX[API existente]
  end

  FE --> APX
  APX -->|Consulta de estado de tareas| A
  V1 --> E
  V2 --> E
  V3 --> E
  E --> S3
  F --> S3
  G --> APX
```
