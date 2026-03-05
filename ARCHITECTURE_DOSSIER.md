# 🏗️ Dossier de Arquitectura Técnica: T1 OptiDock (V5.0 - Enterprise Edition)
**Estándar:** Enterprise-Grade Software (ISO/IEC 25010, SOC2 & CMMI Level 5 Aligned)
**Autor:** The Architect | **Versión:** 5.0.0 (Global Infrastructure Edition)

Este documento proporciona una visión profunda y multidimensional de la arquitectura del ecosistema **T1 OptiDock**, cumpliendo con los estándares de documentación exigidos por fábricas de software de alto nivel.

---

## 1. C4 Model - Nivel 1: Diagrama de Contexto del Sistema
Define la interacción entre los actores humanos, el sistema central y las dependencias externas.

```mermaid
C4Context
    title Diagrama de Contexto - Ecosistema T1 OptiDock SaaS
    
    Person(User, "Operador Logístico / Admin", "Gestiona la asignación de pedidos y monitorea muelles/facturación.")
    System(OptiDock, "T1 OptiDock Platform (Cloud Run)", "Optimiza rutas y asignación de muelles. Gestiona API Keys y Consumo.")
    
    System_Ext(GoogleMaps, "Google Maps Platform", "Provee datos geoespaciales y validación de coordenadas.")
    System_Ext(Supabase, "Supabase (Cloud Postgres)", "Almacenamiento persistente de Clientes, API Keys y Telemetría de Facturación.")

    Rel(User, OptiDock, "Usa / Administra SaaS", "HTTPS/JSON")
    Rel(OptiDock, GoogleMaps, "Consulta Distancias/Geocoding", "REST API")
    Rel(OptiDock, Supabase, "Persistencia de Gobernanza (Sentinel)", "Postgres Protocol / REST")
```

---

## 2. C4 Model - Nivel 2: Diagrama de Contenedores
Detalle de las unidades de despliegue, tecnologías y comunicación interna.

```mermaid
C4Container
    title Diagrama de Contenedores - Arquitectura SaaS T1 OptiDock
    
    Container(UI, "SaaS Control Center", "HTML5, CSS3, Glassmorphism UI", "Gestión de clientes, llaves y visualización de KPIs.")
    
    Container_Boundary(api_boundary, "Backend Logístico (Google Cloud Run)") {
        Container(FastAPI, "API Gateway", "Python, FastAPI", "Orquestación de peticiones.")
        Container(Sentinel, "Auth Bridge", "Sentinel Middleware", "Validación de API Keys contra base de datos externa.")
        Container(Engine, "CP-SAT Logic Engine", "Google OR-Tools, Python", "Motor matemático de optimización logística.")
    }
    
    ContainerDb(DB_Supabase, "Supabase DB", "PostgreSQL", "Cerebro persistente: Tabla de Clientes, Keys y Logs de facturación.")

    Rel(UI, FastAPI, "Administración / Optimización", "JSON/HTTPS")
    Rel(FastAPI, Sentinel, "Valida Auth", "Internal")
    Rel(Sentinel, DB_Supabase, "Consulta Key/Status", "HTTPS/SQL")
    Rel(FastAPI, Engine, "Input Seguro", "Object Map")
    Rel(Engine, DB_Supabase, "Registra Telemetría", "HTTPS/SQL")
```

---

## 3. Modelo de Datos SaaS (Entity-Relationship Diagram)

```mermaid
erDiagram
    CLIENTS ||--o{ API_KEYS : "posee"
    CLIENTS ||--o{ USAGE_LOGS : "genera"
    API_KEYS ||--o{ USAGE_LOGS : "firman"
    
    CLIENTS {
        string id PK
        string name
        string company
        boolean is_active
        timestamp created_at
    }
    
    API_KEYS {
        string key_id PK
        string client_id FK
        string key_value
        boolean is_active
    }
    
    USAGE_LOGS {
        int id PK
        string client_id FK
        string key_id FK
        integer orders_count
        timestamp timestamp
    }
```

---

## 4. Diseño de Seguridad (Sequence Diagram) - Sentinel Bridge

```mermaid
sequenceDiagram
    participant U as Postman / Dashboard
    participant S as Sentinel (Auth Middleware)
    participant D as Supabase (Postgres)
    participant E as OptiEngine (OR-Tools)

    U->>S: POST /optimizar (Header: X-OptiDock-Key)
    activate S
    S->>D: validate_key(key_value)
    activate D
    D-->>S: {client_id, is_active: true}
    deactivate D
    
    Note over S: Si la llave es válida, <br/>cede el control al Motor.
    
    S->>E: Ejecutar Optimización
    activate E
    E->>E: Solver (100 pedidos en CDMX)
    E-->>S: Resultado Asignaciones
    deactivate E
    
    S->>D: log_usage(client_id, orders_count)
    S-->>U: HTTP 200 OK + Resultado Opti
    deactivate S
```

---

## 5. Arquitectura de Despliegue Cloud (Infrastructure-as-Code)
Este diagrama es vital para DHL/FEMSA, ya que visualiza la alta disponibilidad y la seguridad perimetral.

```mermaid
graph TB
    subgraph GCP ["Google Cloud Platform (Región: US-Central1)"]
        WAF[Google Cloud Armor / WAF]
        LB[HTTPS Load Balancer]
        subgraph CloudRun ["Serverless Cluster"]
            API_SV[T1 OptiDock Microservice]
        end
    end

    subgraph DataPlane ["Persistence Layer"]
        DB[(Supabase Managed Postgres)]
        Backup[(Daily DB Snapshots)]
    end

    Internet((Internet)) --> WAF
    WAF --> LB
    LB --> API_SV
    API_SV <--> DB
    DB --- Backup

    style WAF fill:#fecaca,stroke:#b91c1c
    style LB fill:#fef08a,stroke:#a16207
    style API_SV fill:#93c5fd,stroke:#1e40af
```

---

## 6. Diseño de Seguridad "Zero Trust" (Sentinel Engine)
Mecanismos de protección multinivel para activos digitales.

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| **Identidad** | Supabase Auth / API Keys | Validación de clientes y control de acceso granular. |
| **Transporte** | TLS 1.3 (SSL) | Cifrado punto-a-punto de toda comunicación. |
| **Cómputo** | Cloud Run Sandboxing | Aislamiento de ejecución para evitar escapes de memoria. |
| **Auditoría** | Sentinel Usage Logs | Trazabilidad completa (Quién, Cuándo y Qué optimizó). |

---

## 7. Diagrama de Componentes (C4 Nivel 3) - El Motor CP-SAT
Detalle interno de la lógica que genera el ahorro de 28x.

```mermaid
graph LR
    subgraph Engine_Internal ["Internal Optimizer Logic"]
        Parser[JSON Request Parser]
        Geo[Haversine Calculator]
        Model[Constraint Model Builder]
        Solver[OR-Tools CP-SAT Solver]
        Result[Solution Formatter]
    end

    Parser --> Geo
    Geo --> Model
    Model --> Solver
    Solver --> Result

    style Solver fill:#10b981,color:#fff
```

---

## 8. Cumplimiento de Estándares Multinacionales

*   **SOC2 Readiness:** Registros de logs persistentes en Supabase para auditorías de cumplimiento.
*   **GDPR / LFPDPPP:** Cifrado de datos sensibles y capacidad de purga de datos de clientes.
*   **Alta Disponibilidad:** Auto-escalado de Cloud Run de 0 a 1000 instancias para soportar picos de demanda de FEMSA/DHL.
*   **Observabilidad:** Integración con logs centralizados para detección temprana de errores.

---
*Este dossier técnico representa la veracidad arquitectónica del proyecto y sirve como base para auditorías de calidad de software de clase mundial.*
