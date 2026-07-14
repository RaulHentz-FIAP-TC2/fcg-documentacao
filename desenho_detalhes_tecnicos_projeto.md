# Plano de Implementacao - FIAP Cloud Games (FCG) - Fase 2

## 1. Visao Geral da Arquitetura

### 1.1 Diagrama Textual da Arquitetura

```text
                            +------------------+
                            |    Cliente HTTP   |
                            +--------+---------+
                                     |
                 +-------------------+-------------------+
                 |                                       |
                 v                                       v
        +--------+--------+                   +---------+--------+
        |   UsersAPI      |                   |   CatalogAPI     |
        |  (apl-usuarios) |                   | (apl-catalogo)   |
        +--------+--------+                   +---------+--------+
                 |                                       |
     +-----------+-----------+           +--------------+---------------+
     |           |           |           |              |               |
     v           v           v           v              v               v
 +-------+  +-------+  +--------+  +-------+    +-----------+   +-----------+
 |MongoDB|  | Redis |  |RabbitMQ|  |MongoDB|    |  RabbitMQ  |   |   Redis   |
 | users |  | token |  |publish |  |catalog|    |  publish   |   |  (read)   |
 +-------+  +-------+  +---+----+  +-------+    +-----+-----+   +-----------+
                            |                          |
            UserCreatedEvent|              OrderPlacedEvent
                            |                          |
                            v                          v
                 +----------+----------+     +---------+---------+
                 | NotificationsAPI    |     |   PaymentsAPI     |
                 | (apl-notificacoes)  |     | (apl-pagamentos)  |
                 +----------+----------+     +---------+---------+
                            ^                          |
                            |                          |
                            |    PaymentProcessedEvent |
                            +--------------------------+
                                                       |
                                                       v
                                              +--------+--------+
                                              |   CatalogAPI    |
                                              | (consumer)      |
                                              +-----------------+
```

### 1.2 Bounded Contexts (DDD)

| Bounded Context | Microsservico | Responsabilidade |
|-----------------|---------------|------------------|
| Identity & Access | apl-usuarios-fcg | Gestao de identidade, autenticacao JWT, autorizacao por papel |
| Game Catalog | apl-catalogo-jogos-fcg | Ciclo de vida de jogos, inicio de compra, biblioteca do usuario |
| Payment Processing | apl-pagamentos-fcg | Simulacao de processamento de pagamento |
| Notification | apl-notificacoes-fcg | Disparo de notificacoes (simulado via console) |

### 1.3 Decisoes Arquiteturais e Justificativas

| Decisao | Justificativa |
|---------|---------------|
| MassTransit sobre RabbitMQ | Abstrai transport, facilita retry/dead-letter, suporta saga/outbox futuramente |
| MongoDB por microsservico (databases separados) | Isolamento de dados; cada servico gerencia seu schema |
| Redis para token JWT | Permite revogacao de token e verificacao distribuida sem acoplamento sincrono entre APIs |
| Multi-stage Docker build | Imagem final menor e mais segura (runtime-only) |
| ClusterIP para services internos | Sem exposicao externa; acesso via port-forward para debug |
| ConfigMap + Secret | Separacao clara entre config nao-sensivel e credenciais |
| DDD tatico por camada | Regras no Domain, orquestracao no Application, IO no Infrastructure |

---

## 2. Estrutura de Pastas Padrao

### 2.1 Estrutura de Cada Repositorio de Microsservico

```text
apl-<nome>-fcg/
├── Apps/
│   ├── <nome-aplicacao>.sln
│   ├── src/
│   │   ├── <nome-aplicacao>.Api/
│   │   │   ├── Controllers/
│   │   │   ├── Middleware/
│   │   │   ├── Extensions/
│   │   │   ├── Program.cs
│   │   │   ├── appsettings.json
│   │   │   └── <nome-aplicacao>.Api.csproj
│   │   ├── <nome-aplicacao>.Application/
│   │   │   ├── DTOs/
│   │   │   ├── Interfaces/
│   │   │   ├── Services/
│   │   │   ├── Validators/
│   │   │   ├── Mappings/
│   │   │   └── <nome-aplicacao>.Application.csproj
│   │   ├── <nome-aplicacao>.Domain/
│   │   │   ├── Entities/
│   │   │   ├── ValueObjects/
│   │   │   ├── Enums/
│   │   │   ├── Events/
│   │   │   ├── Interfaces/
│   │   │   └── <nome-aplicacao>.Domain.csproj
│   │   └── <nome-aplicacao>.Infrastructure/
│   │       ├── Persistence/
│   │       │   ├── Repositories/
│   │       │   └── Mappings/
│   │       ├── Messaging/
│   │       │   ├── Publishers/
│   │       │   └── Consumers/
│   │       ├── Security/
│   │       ├── Cache/
│   │       └── <nome-aplicacao>.Infrastructure.csproj
│   └── tests/
│       ├── <nome-aplicacao>.UnitTests/
│       │   └── <nome-aplicacao>.UnitTests.csproj
│       └── <nome-aplicacao>.IntegrationTests/
│           └── <nome-aplicacao>.IntegrationTests.csproj
├── k8s/
│   ├── deployment.yml
│   ├── service.yml
│   ├── configmap.yml
│   └── secret.yml
├── Dockerfile
├── .dockerignore
└── README.md
```

### 2.2 Convencoes de Nomenclatura

| Elemento | Convencao | Exemplo |
|----------|-----------|---------|
| Solution | `FcgUsers.sln` | `FcgUsers.sln` |
| Projeto Api | `FcgUsers.Api` | namespace `FcgUsers.Api` |
| Projeto Application | `FcgUsers.Application` | namespace `FcgUsers.Application` |
| Projeto Domain | `FcgUsers.Domain` | namespace `FcgUsers.Domain` |
| Projeto Infrastructure | `FcgUsers.Infrastructure` | namespace `FcgUsers.Infrastructure` |
| Entidade | PascalCase, substantivo | `User`, `Game`, `Order` |
| Value Object | PascalCase, substantivo descritivo | `Email`, `Password`, `Price` |
| Interface | Prefixo I | `IUserRepository`, `IEventPublisher` |
| DTO | Sufixo Request/Response | `CreateUserRequest`, `UserResponse` |
| Evento | PascalCase + Event | `UserCreatedEvent` |
| Controller | Sufixo Controller | `UsersController` |
| Service (Application) | Sufixo Service | `UserService` |
| Repository (Infra) | Sufixo Repository | `UserRepository` |

### 2.3 Nomes das Solutions e Projetos por Microsservico

| Repositorio | Solution | Api | Application | Domain | Infrastructure |
|-------------|----------|-----|-------------|--------|----------------|
| apl-usuarios-fcg | FcgUsers.sln | FcgUsers.Api | FcgUsers.Application | FcgUsers.Domain | FcgUsers.Infrastructure |
| apl-catalogo-jogos-fcg | FcgCatalog.sln | FcgCatalog.Api | FcgCatalog.Application | FcgCatalog.Domain | FcgCatalog.Infrastructure |
| apl-pagamentos-fcg | FcgPayments.sln | FcgPayments.Api | FcgPayments.Application | FcgPayments.Domain | FcgPayments.Infrastructure |
| apl-notificacoes-fcg | FcgNotifications.sln | FcgNotifications.Api | FcgNotifications.Application | FcgNotifications.Domain | FcgNotifications.Infrastructure |

---


