# 📋 Requisitos do Sistema – MovieMatch

Esta seção apresenta o levantamento de requisitos do sistema **MovieMatch**, dividido entre os **Requisitos Funcionais** que estão organizados em Épicos e Histórias de Usuário extraídas do *Product Backlog* no Jira, com a indicação do status de entrega de cada item, e **Requisitos Não-Funcionais**, que definem os critérios técnicos, de arquitetura e de qualidade adotados durante o desenvolvimento.

---

## 1. Requisitos Funcionais (Histórias de Usuário)

Abaixo estão listadas as 12 histórias de usuário planejadas para o projeto, separadas por seus respectivos Épicos e a numeração da scrum respectiva:

### Épico: Sistema de Autenticação (`SCRUM-23`)
| ID | História de Usuário | Descrição / Objetivo | Status de Entrega |
| :--- | :--- | :--- | :--- |
| **SCRUM-19** | Criar uma conta utilizando endereço de e-mail | Permitir que novos usuários realizem seu cadastro na plataforma informando e-mail e senha. | Entregue |
| **SCRUM-28** | Fazer login e logout | Permitir que usuários cadastrados acessem sua conta de forma segura e encerrem a sessão quando desejarem. | Entregue |

### Épico: Catálogo de Filmes (`SCRUM-24`)
| ID | História de Usuário | Descrição / Objetivo | Status de Entrega |
| :--- | :--- | :--- | :--- |
| **SCRUM-13** | Buscar um filme por nome, ator ou diretor | Permitir que o usuário pesquise obras específicas no catálogo utilizando palavras-chave. | Entregue |
| **SCRUM-16** | Receber sugestões das pessoas que têm gostos parecidos | Exibir recomendações de filmes baseadas na compatibilidade de avaliações com outros usuários. | Não entregue |
| **SCRUM-17** | Filtrar filmes produzidos por um mesmo diretor/estúdio | Facilitar a descoberta de obras filtrando o catálogo por direção ou produção específica. | Entregue |
| **SCRUM-18** | Filtrar estrelados por um mesmo ator | Permitir que o usuário liste todos os filmes disponíveis no catálogo que contam com determinado ator/atriz. | Entregue |

### Épico: Sistema de Avaliações (`SCRUM-25`)
| ID | História de Usuário | Descrição / Objetivo | Status de Entrega |
| :--- | :--- | :--- | :--- |
| **SCRUM-14** | Avaliar um filme com nota (estrelas) | Permitir que o usuário atribua uma pontuação (em estrelas) aos filmes que assistiu. | Entregue |
| **SCRUM-15** | Editar ou apagar minha avaliação | Garantir que o usuário possa alterar a nota atribuída anteriormente ou remover sua avaliação. | Entregue |
| **SCRUM-21** | Ter acesso ao meu histórico de avaliações | Disponibilizar uma área onde o usuário visualize todos os filmes já avaliados por ele. | Entregue |

### Épico: Experiência de Usuário (`SCRUM-26`)
| ID | História de Usuário | Descrição / Objetivo | Status de Entrega |
| :--- | :--- | :--- | :--- |
| **SCRUM-27** | Conectar com uma pessoa compatível | Permitir a interação/conexão entre usuários que possuem alta afinidade cinematográfica. | Não entregue |
| **SCRUM-20** | Alterar dados do perfil | Permitir que o usuário edite suas informações pessoais e preferências cadastradas. | Entregue |
| **SCRUM-22** | Receber atualizações de novos lançamentos | Notificar ou exibir ao usuário os filmes recém-adicionados ou lançados recentemente. | Entregue |

> **Nota:** O épico `SCRUM-12 - Infraestrutura` refere-se a tarefas técnicas de configuração inicial e bootstrap do repositório, não sendo classificado como requisito funcional de usuário.

---

## 2. Requisitos Não-Funcionais

* **RNF01 - Arquitetura e Separação de Camadas:** O sistema deve possuir uma interface gráfica web (*Frontend*) desacoplada de um *Backend* desenvolvido utilizando conceitos de Orientação a Objetos.
* **RNF02 - Gerenciamento de Sessão e Segurança:** O acesso às funcionalidades de avaliação, histórico e conexões deve ser restrito a usuários autenticados, garantindo o controle de sessão ativo e proteção contra acessos não autorizados.
* **RNF03 - Portabilidade e Ambiente Containerizado:** A aplicação deve ser empacotada utilizando Docker, assegurando que o ambiente de execução funcione de maneira padronizada em diferentes máquinas.
* **RNF04 - Usabilidade e Responsividade:** A interface web (desenvolvida com Next.js/TypeScript) deve ser intuitiva, responsiva e oferecer *feedback* visual claro para ações como busca, filtragem e atribuição de notas.
* **RNF05 - Persistência de Dados:** Os dados de usuários, catálogo, avaliações e conexões devem ser armazenados de forma persistente e íntegra em banco de dados.
* **RNF06 - Manutenibilidade e Versionamento:** O código-fonte deve seguir boas práticas de organização modular e estar integralmente versionado em repositório único no GitHub, rastreado via *sprints* no Jira.