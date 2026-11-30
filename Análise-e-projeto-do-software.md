# Análise e Projeto do Software

## 1. Projeto Arquitetural

O **MovieMatch** adota uma arquitetura **Cliente-Servidor desacoplada** organizada em um *monorepo* (`apps/www` e `apps/api`), orquestrada via **Docker Compose**. A separação entre interface e regras de negócio permite evolução independente das camadas, facilidade de testes automatizados e padronização do ambiente de execução.

* **Camada de Apresentação (`apps/www`):** Aplicação web desenvolvida em **Next.js (React + TypeScript)**, responsável pela renderização das páginas, gerenciamento de estado de interface, validação inicial de formulários e comunicação com a API REST.
* **Camada de Aplicação / API (`apps/api`):** Serviço RESTful construído em **NestJS (Node.js + TypeScript)** com arquitetura modular baseada em domínios, validação de contratos via **Zod** (`ZodValidationPipe`) e autenticação stateless via **JWT**.
* **Camada de Persistência (`db`):** Banco de dados relacional **PostgreSQL 17**, acessado através do ORM **Prisma** com controle de evolução de esquema por meio de *migrations*.
* **Integrações Externas e Auxiliares:**
  * **TMDB API (The Movie Database):** Fonte externa consumida pelo cliente HTTP dedicado (`TmdbClient`) para consulta de catálogos, detalhes de filmes, elencos e estúdios.
  * **Servidor SMTP / Mailpit:** Serviço de envio de e-mails transacionais (verificação de conta e notificações) via **Nodemailer**. O Servidor SMTP: em desenvolvimento, o Mailpit captura os e-mails; em produção, é usado um servidor SMTP real.

### Diagrama de Arquitetura e Implantação (Docker)

```mermaid
flowchart LR
    User(["Usuário (Navegador)"])

    subgraph Docker["Ambiente Orquestrado (Docker Compose)"]
        WWW["Frontend Web<br/>Next.js (apps/www)<br/>Porta: 3000"]
        API["Backend API REST<br/>NestJS (apps/api)<br/>Porta: 3001"]
        DB[("PostgreSQL 17<br/>(db)<br/>Porta: 5432")]
        SMTP["Mailpit (SMTP / Web)<br/>Portas: 1025 / 8025"]
    end

    TMDB(("TMDB API<br/>(Serviço Externo)"))

    User <-->|"HTTP / HTTPS"| WWW
    WWW <-->|"REST API (JSON + JWT)"| API
    API <-->|"Prisma ORM (TCP)"| DB
    API -->|"SMTP (Nodemailer)"| SMTP
    API <-->|"HTTPS (Bearer Token)"| TMDB

```
## 2. Projeto de Componentes
O sistema foi dividido em módulos coesos tanto no front-end (apps/www) quanto no back-end (apps/api), seguindo a organização por domínio de negócio (Feature-Sliced / Domain Modules).
### 2.1. Diagrama de Pacotes (Organização Lógica)

```mermaid
flowchart LR
    subgraph WWW ["Frontend (apps/www - Next.js App Router)"]
        direction TB
        PUB["Rotas públicas<br/>/ (login), register, verify-email"]
        PRIV["Rotas protegidas (private)<br/>busca, avaliações, histórico,<br/>matches, perfil, lançamentos"]
        UI["Componentes de UI<br/>(design system + Storybook)"]
        PUB --> UI
        PRIV --> UI
    end

    subgraph API ["Backend (apps/api - NestJS)"]
        direction TB
        AUTH["auth<br/>cadastro, login, JWT, /auth/me"]
        USERS["users<br/>perfil do usuário"]
        MOVIES["movies<br/>busca, filtros, detalhes (TMDB)"]
        RATINGS["ratings<br/>avaliar, editar, apagar, histórico"]
        AFF["affinity<br/>afinidade e matches"]
        NOTIF["notifications<br/>lançamentos por gênero"]
        MAIL["mail<br/>e-mails transacionais"]
        COMMON["common<br/>pipes, guards e utilitários"]
        PRISMA["prisma<br/>PrismaService e migrations"]

        AUTH --> USERS
        AUTH --> MAIL
        AUTH --> COMMON
        RATINGS --> AUTH
        USERS --> AUTH
        AFF --> RATINGS
        AFF --> AUTH
        NOTIF --> RATINGS
        NOTIF --> MOVIES
        NOTIF --> AUTH
        MOVIES --> AUTH
        USERS --> PRISMA
        RATINGS --> PRISMA
        AFF --> PRISMA
    end

    DB[("PostgreSQL 17")]
    TMDB(["TMDB API"])
    SMTP(["Servidor SMTP / Mailpit"])

    PUB -- "REST (JSON)" --> AUTH
    PRIV -- "REST (JSON + JWT)" --> API
    PRISMA -- "Prisma ORM (TCP)" --> DB
    MOVIES -- "HTTPS (Bearer Token)" --> TMDB
    MAIL -- "SMTP (Nodemailer)" --> SMTP
```