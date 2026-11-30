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
        PUB["app/ (rotas públicas)<br/>login, register, verify-email"]
        PRIV["app/(private) (rotas protegidas)<br/>search, movies/[id], history,<br/>matches, profile"]
        FEAT["features/<br/>módulos por funcionalidade"]
        SHARED["shared/<br/>componentes e utilitários comuns"]
        PUB --> FEAT
        PRIV --> FEAT
        FEAT --> SHARED
    end

    subgraph API ["Backend (apps/api - NestJS)"]
        direction TB
        AUTH["auth<br/>cadastro, login, JWT, /auth/me"]
        USERS["users<br/>UsersModule e ProfileModule (perfil)"]
        MOVIES["movies<br/>busca, filtros, detalhes"]
        RATINGS["ratings<br/>avaliar, editar, apagar, histórico"]
        AFF["affinity<br/>afinidade e matches"]
        NOTIF["notifications<br/>lançamentos por gênero"]
        MAIL["mail<br/>e-mails transacionais"]
        COMMON["common<br/>pipes e utilitários"]
        PRISMA["prisma<br/>acesso ao banco"]

        AUTH --> USERS
        AUTH --> MAIL
        AFF --> RATINGS
        NOTIF --> RATINGS
        NOTIF --> MOVIES
        USERS --> PRISMA
        RATINGS --> PRISMA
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

1. **Frontend:** segue o *App Router* do Next.js: as rotas públicas (login, cadastro e verificação de e-mail) ficam separadas das rotas protegidas, agrupadas em `(private)` (busca, página do filme, histórico, matches e perfil). A lógica de cada funcionalidade fica em `features`, e os elementos reutilizáveis, em `shared`.
2.** Backend:**  o `AppModule` é o módulo raiz da aplicação e compõe os módulos de domínio (`PrismaModule`, `AuthModule`, `MoviesModule`, `RatingsModule`, `AffinityModule` e `ProfileModule`), seguindo o padrão de módulos do NestJS. Cada pacote representa um domínio de negócio e segue uma organização em camadas (por exemplo, no pacote `users`: controller, service, repository, entity e schemas de validação com Zod).
O pacote `auth` utiliza os pacotes `users` e `mail` para cadastrar e verificar usuários e disponibiliza o `JwtAuthGuard` para proteger as rotas dos demais pacotes. O pacote `ratings` guarda as avaliações, e dele dependem `affinity` (cálculo dos matches) e `notifications` (recomendação de lançamentos por gênero, consultados via `movies`). Apenas `movies` e `mail` se comunicam com serviços externos (TMDB e SMTP), o que isola essas integrações do restante do sistema.