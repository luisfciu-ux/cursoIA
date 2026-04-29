# ARCHITECTURE.md

> Documento base de arquitectura del workspace, alineado con el stack y los estandares de ForzaTech v3 descritos en `copilot-instructions.md`.
> Actualizar este archivo cuando el repositorio se concrete en uno o mas servicios reales.

---

## Proposito

Este workspace define una arquitectura objetivo para soluciones ForzaTech que prioriza:

- backend .NET con Clean Architecture,
- integracion event-driven con NATS JetStream,
- workflows duraderos con Temporal.io,
- seguridad centralizada con Keycloak y Apache APISIX,
- despliegue automatizado sobre Kubernetes con Rancher,
- y observabilidad, calidad y entrega continua como requisitos base.

Mientras el repositorio no represente un servicio de dominio concreto, este documento funciona como baseline tecnico y de documentacion para los proyectos que se generen aqui.

---

## Arquitectura Objetivo

```mermaid
flowchart LR
    Web["Frontend Web\nAngular o React"]
    Mobile["Aplicacion Mobile\nFlutter"]
    Gateway["Apache APISIX\nAPI Gateway"]
    Keycloak["Keycloak\nOIDC / OAuth 2.0"]
    Api[".NET Core API\nClean Architecture"]
    Worker[".NET Worker\nEventos y Jobs"]
    Pg[("PostgreSQL\nTransaccional")]
    Nats[["NATS JetStream\nMensajeria"]]
    Temporal["Temporal.io\nWorkflows"]
    ClickHouse[("ClickHouse\nAnalitica")]
    Secrets["Vault / K8s Secrets"]

    Web -->|HTTPS| Gateway
    Mobile -->|HTTPS| Gateway
    Gateway -->|openid-connect| Keycloak
    Gateway -->|JWT validado| Api
    Api -->|EF Core| Pg
    Api -->|Publica eventos| Nats
    Worker -->|Consume eventos| Nats
    Api -->|Inicia workflows| Temporal
    Temporal -->|Activities| Worker
    Worker -->|Carga analitica| ClickHouse
    Api -->|Lee secretos| Secrets
    Worker -->|Lee secretos| Secrets
```

### Objetivos de esta arquitectura

- Separar responsabilidades de dominio, aplicacion, infraestructura y exposicion.
- Favorecer desacoplamiento entre componentes sincronos y asincronos.
- Evitar autenticacion propia y concentrar controles de acceso en la plataforma.
- Mantener la via de despliegue y observabilidad estandarizada.

---

## Capas de la Aplicacion Backend

```mermaid
flowchart TB
    Presentation["Presentation\nControllers / Middleware / API Config"]
    Application["Application\nCQRS / DTOs / Validacion / Casos de uso"]
    Domain["Domain\nEntities / Value Objects / Interfaces"]
    Infrastructure["Infrastructure\nPersistence / NATS / Temporal / External Services"]

    Presentation --> Application
    Application --> Domain
    Infrastructure --> Domain
    Presentation -. usa implementaciones .-> Infrastructure
```

| Capa | Responsabilidad principal |
|------|---------------------------|
| Domain | Modelado de negocio, reglas puras, contratos de repositorio |
| Application | Commands, queries, handlers, DTOs, validacion y orquestacion |
| Infrastructure | EF Core, repositorios, mensajeria, workflows, integraciones externas |
| Presentation | Controllers, middleware, configuracion HTTP y exposicion de endpoints |

### Reglas obligatorias

- Usar CQRS con MediatR para separar comandos y consultas.
- Mantener Repository Pattern y Unit of Work en la capa de infraestructura.
- No mover reglas de negocio a controllers, clientes HTTP o repositorios.
- Aplicar SOLID en servicios, handlers y componentes reutilizables.

---

## Flujo de Autenticacion

```mermaid
sequenceDiagram
    participant Cliente as Cliente Web/Mobile
    participant KC as Keycloak
    participant APISIX as Apache APISIX
    participant API as .NET Core API

    Cliente->>KC: Authorization Code Flow + PKCE
    KC-->>Cliente: Access token y refresh token
    Cliente->>APISIX: Request HTTPS + Bearer JWT
    APISIX->>KC: Validacion de token y claims
    KC-->>APISIX: Token valido, roles y permisos
    APISIX->>API: Request autenticada
    API-->>APISIX: Response de negocio
    APISIX-->>Cliente: Response HTTP
```

### Lineamientos de seguridad

- Keycloak es la unica fuente de autenticacion y autorizacion.
- APISIX es el unico punto de entrada hacia APIs publicas.
- Todos los endpoints deben validar inputs y permisos.
- TLS 1.2+ es obligatorio en trafico externo.
- mTLS entre servicios internos debe habilitarse cuando el entorno lo requiera.

---

## Flujo Event-Driven y Workflows

```mermaid
sequenceDiagram
    participant API as .NET Core API
    participant PG as PostgreSQL
    participant Outbox as Outbox Pattern
    participant NATS as NATS JetStream
    participant Worker as .NET Worker
    participant TMP as Temporal.io
    participant CH as ClickHouse

    API->>PG: INSERT/UPDATE en transaccion
    API->>Outbox: Registra evento de dominio
    Outbox-->>NATS: Publicacion confiable
    NATS-->>Worker: Entrega evento
    Worker->>TMP: Ejecuta o continua workflow
    Worker->>CH: Proyeccion analitica
```

### Criterios de uso

- NATS JetStream se usa para eventos ligeros entre microservicios.
- Temporal.io se reserva para procesos multi-paso, sagas y reconciliaciones.
- Outbox Pattern se usa cuando se requiere garantizar consistencia entre base de datos y publicacion de eventos.
- ClickHouse se usa solo como almacenamiento de consulta analitica.

---

## Stack Tecnologico Base

### Backend

| Componente | Tecnologia | Estandar |
|------------|------------|----------|
| Framework | .NET Core LTS | C# con estilo Microsoft |
| Arquitectura | Clean Architecture | Domain / Application / Infrastructure / Presentation |
| Patrones | CQRS + MediatR + Repository + Unit of Work | SOLID |
| ORM | Entity Framework Core | Migrations versionadas en Git |
| Resiliencia | Polly | Retry, backoff, circuit breaker y timeout |
| Logging | Serilog | JSON estructurado |
| Tests | xUnit + Moq | Cobertura minima 80% |

### Frontend y mobile

| Area | Tecnologia | Estandar |
|------|------------|----------|
| Angular | Angular + NgRx o Signals | Smart/Dumb components, Lazy Loading |
| React | React + Hooks + React Query + Zustand | Estructura `features/` |
| Mobile | Flutter + Dart | Clean Architecture con BLoC o Riverpod |

### Plataforma

| Area | Tecnologia | Estandar |
|------|------------|----------|
| API Gateway | Apache APISIX | Configuracion declarativa en YAML |
| IAM | Keycloak | OIDC/OAuth 2.0 + PKCE |
| Orquestacion | Kubernetes 1.30+ con Rancher | GitOps para despliegues |
| CI/CD | GitHub Actions | Calidad, build, test, imagen, deploy |
| Contenedores | Docker multi-stage | Escaneo con Trivy |
| Secretos | Vault o Kubernetes Secrets | Nunca en codigo fuente |

---

## Convenciones Tecnicas

### Naming

```text
C# / .NET
PascalCase     -> clases, interfaces, metodos, propiedades publicas
camelCase      -> variables locales, parametros
I-prefix       -> interfaces
Async-suffix   -> metodos async
Exception      -> excepciones personalizadas

PostgreSQL
snake_case     -> tablas, columnas, indices
plural         -> tablas
*_id           -> claves primarias y foraneas

NATS subjects
{dominio}.{entidad}.{accion}

Git branches
feature/{ticket}-descripcion
fix/{ticket}-descripcion
release/{version}
```

### Estructura recomendada

```text
src/
  Domain/
    Entities/
    ValueObjects/
    Interfaces/
  Application/
    Commands/
    Queries/
    DTOs/
  Infrastructure/
    Persistence/
    Messaging/
    ExternalServices/
    Workflows/
  Presentation/
    Controllers/
    Middleware/

tests/
  UnitTests/
  IntegrationTests/
```

---

## Pipeline de Entrega

```mermaid
flowchart LR
    PR["Pull Request"] --> Codacy["Codacy\nSin issues criticos o altos"]
    Codacy --> Build["Build aplicacion"]
    Build --> Tests["Tests unitarios\nCobertura >= 80%"]
    Tests --> Trivy["Trivy scan"]
    Trivy --> Docker["Docker multi-stage build"]
    Docker --> Dev["Deploy automatico a dev/staging"]
    Dev --> Smoke["Smoke tests"]
    Smoke --> Gate["Aprobacion manual"]
    Gate --> Prod["Deploy a produccion"]
```

Todo PR debe pasar este flujo antes de merge. No se debe proponer codigo que introduzca issues criticos o altos en Codacy.

---

## Seguridad y Operacion

- OWASP Top 10 es el minimo de referencia.
- No incluir credenciales, tokens ni datos de clientes en codigo, prompts o documentacion.
- La configuracion sensible debe obtenerse desde Vault o Kubernetes Secrets.
- Las aplicaciones deben producir logs estructurados y trazables.
- La arquitectura debe ser apta para revision humana antes de merge y despliegue.

---

## Siguientes Extensiones Esperadas

Cuando este repositorio se convierta en un servicio real, ampliar este archivo con:

- nombre y dominio del servicio,
- responsables tecnicos,
- subjects concretos de NATS,
- workflows reales de Temporal,
- variables de entorno sin valores sensibles,
- ADRs en `docs/adr/`,
- y diagramas de contenedores o secuencia especificos del negocio.

---

Generado usando el estandar ForzaTech v3 definido en `copilot-instructions.md`.
