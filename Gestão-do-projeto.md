# 📊 Gestão do Projeto – MovieMatch

## 1. Metodologia Utilizada
O desenvolvimento do software foi conduzido utilizando a metodologia ágil **Scrum**, adaptada ao cronograma e às entregas acadêmicas da disciplina de Processo de Desenvolvimento de Software.

O ciclo de trabalho foi estruturado em **4 Sprints** iterativas e incrementais, gerenciadas por meio do **Jira** (utilizando o *Scrum Board* para acompanhamento visual do fluxo de tarefas e estimativas em *Story Points*) e integradas ao repositório único no **GitHub**.

### Cerimônias e Entregáveis do Processo 
* **Definição de Escopo e Workshop de Requisitos:** Alinhamento inicial entre a equipe de desenvolvimento e a cliente (professora), cadastro dos membros no Jira e definição da visão do produto.
* **Sprint Planning (Planejamento):** Realizada no início de cada *sprint* para selecionar as Histórias de Usuário prioritárias do *Product Backlog*, quebrá-las em tarefas técnicas (*tasks*) e atribuir estimativas de esforço.
* **Desenvolvimento e Acompanhamento:** Execução das tarefas planejadas com atualização contínua do quadro Kanban (*Tarefas pendentes*, *Em andamento*, *Concluído*) no Jira.
* **Sprint Review (Revisão):** Realizada ao final de cada ciclo mediante gravação de vídeo demonstrativo apresentando o status do *Scrum Board*, as tarefas concluídas e o incremento funcional do software em execução.

---

## 2. Papéis dos Integrantes
A equipe foi organizada definindo responsabilidades claras para garantir a gestão do backlog e o desenvolvimento técnico da aplicação:

| Integrante | Papel no Scrum | Principais Responsabilidades |
| :--- | :--- | :--- |
| **Pedro Henrique Gomes e Frreira** | **Product Owner (PO)** | Definição e priorização das histórias no *Product Backlog*, validação dos critérios de aceitação e alinhamento com os objetivos do produto. |
| **Cauã Gozzer de Moraes Carbonell** | **Scrum Master / Dev** | Facilitação das cerimônias, remoção de impedimentos, atualização do *Scrum Board* no Jira e desenvolvimento Backend. |
| **João Gabriel Menegatti Cortezzi Ferreira** | **Developer** | Desenvolvimento Backend, modelagem de dados, integração e testes. |
| **Lara Zuleika Antunes Silva** | **Developer** | Desenvolvimento Frontend e documentação. |
| **Karyna Silva Leite** | **Developer** | Desenvolvimento Frontend e documentação. |
| **Samuel Victor Moreira Oripes** | **Design (UI/UX)** | Criação da identidade visual, prototipação de telas (UI/UX).|

> **Nota:** Embora o papel de *Scrum Master* tenha sido formalmente atribuído para coordenar o fluxo de trabalho, todos os integrantes da equipe atuaram de forma colaborativa no cadastro de histórias, criação de subtarefas e atualização contínua do *Scrum Board* no Jira ao longo das sprints.
---

## 3. Números do Projeto (Descrição Quantitativa) 
Abaixo estão consolidados os principais indicadores e marcos temporais do projeto:

* **Data de Kick-off (Workshop de Requisitos):** 26/10
* **Data de Entrega Final:** 02/12
* **Total de Sprints:** 4 Sprints com 2 entregas cada, sendo elas a *planning* da próxima sprint e o *review* do que foi executado na sprint atual:
  * **Sprint 1:** 28/10 – 02/11
  * **Sprint 2:** 03/11 – 12/11
  * **Sprint 3:** 13/11 – 23/11
  * **Sprint 4:** 24/11 – 30/11
* **Total de Épicos:** 5 Épicos (1 de Infraestrutura + 4 Funcionais)
* **Total de Histórias de Usuário:** 12 Histórias funcionais (além de 2 itens técnicos de configuração inicial)
* **Cerimônias Realizadas:** 1 Workshop de Requisitos, 3 *Sprint Plannings* formais (Sprints 2, 3 e 4) e 4 *Sprint Reviews*.

### Cronograma Executado
| Marco / Cerimônia | Data | Entregável |
| :--- | :--- | :--- |
| Definição do Grupo e Tema | Até 16/10 | Cadastro do grupo e tema no Teams (`[EInicial]`) |
| Workshop de Requisitos (Kick-off) | 26/10 | Cadastro no Jira e alinhamento de requisitos |
| **Sprint 1** (Início – Fim) | 28/10 – 02/11 | Organização do backlog, criação do repositório GitHub e vídeo de Review (`[E1]`) |
| **Sprint 2** (Planning – Review) | 03/11 – 12/11 | Vídeo de Planning (`[E2-Planning]`) e vídeo de Review com incremento funcional (`[E2-Review]`) |
| **Sprint 3** (Planning – Review) | 13/11 – 23/11 | Vídeo de Planning (`[E3-Planning]`) e vídeo de Review com incremento funcional (`[E3-Review]`) |
| **Sprint 4** (Planning – Review) | 24/11 – 30/11 | Vídeo de Planning (`[E4-Planning]`) e vídeo de Review final (`[E4-Review]`) |
| Entrega Final e Seminário | 02/12 | Código-fonte no GitHub, Wiki completa e apresentação (`[EFinal]`) |

### Métricas e Gráficos de Acompanhamento (Jira)

> *(Nota: Devido às restrições do plano gratuito do Jira utilizado no projeto — que não habilita nativamente o gráfico de Burndown tradicional para projetos gerenciados pela equipe — apresentamos os indicadores de fluxo extraídos da aba de Relatórios para evidenciar o ritmo de entregas das sprints).*

#### 1. Fluxo de Criação vs. Conclusão de Tickets

<p align="center">
  <img alt="tickets criados vs concluidos" src="https://github.com/user-attachments/assets/c22f7f18-1c35-48d5-a9a8-267c1f30aa07" width="700">
  <br>
  <em>Figura 1 – Contagem de tickets criados versus concluídos por data ao longo de novembro.</em>
</p>

**Análise:** Observa-se que os picos de criação de tarefas (linha azul) coincidem com as datas das *Sprint Plannings* (01/11, 13/11 e 24/11), momento em que as histórias foram quebradas em subtarefas técnicas. Os picos de conclusão (linha verde) concentram-se nos encerramentos de cada ciclo (especialmente em 23/11 e 29/11), demonstrando cadência constante de entrega até o fechamento da Sprint 4.

#### 2. Distribuição por Status e Tipo de Item
<p align="center">
  <img alt="itens por tipo" src="https://github.com/user-attachments/assets/07cd58db-1168-4686-9e7d-6e89771cec7d" width="450">
  <br>
  <em>Figura 2 – Distribuição dos 75 itens do projeto por status.</em>
</p>

<p align="center">
  <img alt="itens por status" src="https://github.com/user-attachments/assets/0cdaf8ad-c5da-4cae-88a7-495642877582" width="450">
  <br>
  <em>Figura 3 – Distribuição dos 75 itens do projeto por tipo</em>
</p>

**Análise:** Dos **75 itens** totais cadastrados no Jira, a ampla maioria é composta por **Subtasks** (subtarefas técnicas vinculadas às histórias), comprovando o cumprimento da regra de decomposição de todas as histórias do sprint em atividades menores. A distribuição de status reflete a conclusão quase total do escopo planejado, restando apenas os itens não priorizados no backlog.

#### 3. Tempo de Ciclo Médio (Cycle Time)

<p align="center">
  <img alt="itens por data de conclusão" src="https://github.com/user-attachments/assets/467bacd3-ace8-418e-88c8-109afdd7f812" width="450">
  <br>
  <em>Figura 4 – Tempo de ciclo médio (em dias) dos tickets por data de conclusão.</em>
</p>

**Análise:** O tempo médio de resolução das tarefas manteve-se majoritariamente abaixo de **2 a 4 dias**, com um pico pontual em meados de novembro decorrente de tarefas mais complexas de integração entre frontend, backend e banco de dados, estabilizando-se novamente na reta final (Sprint 4).

---

## 4. Evolução do Backlog e Transbordos

### Backlog Inicial
O *Product Backlog* inicial foi estruturado durante o Workshop de Requisitos e o início da Sprint 1, contemplando 12 histórias de usuário distribuídas em 4 épicos principais (*Sistema de Autenticação*, *Catálogo de Filmes*, *Sistema de Avaliações* e *Experiência de Usuário*), além do épico técnico de *Infraestrutura*.
<p align="center">
  <img alt="backlog inicial" src= "https://github.com/user-attachments/assets/1c63d262-313a-4bbc-a341-573bedb3a720"  width="1150">
  <br>
  <em>Figura 5 – Backlog inicial.</em>
</p>

### Backlog Final e Análise de Execução

<p align="center">
  <img alt="backlog final-provisorio" src="https://github.com/user-attachments/assets/77199bf7-7343-4f02-8c46-f9742be7063c" width="1050">
  <br>
  <em>Figura 6 – Backlog final.</em>
</p>

**Discussão sobre o Planejado vs. Executado e Transbordos:**
* **Execução do Escopo:** Das **12 histórias de usuário** planejadas inicialmente no *Product Backlog*, **10 histórias foram integralmente concluídas e entregues** ao longo das 4 sprints (sendo 4 histórias finalizadas na Sprint 4: `SCRUM-17`, `SCRUM-20`, `SCRUM-21` e `SCRUM-22`, totalizando 43 *Story Points* entregues neste último ciclo).
* **Transbordos:** Duas histórias permaneceram no backlog sem execução (`SCRUM-16` – *Receber sugestões das pessoas que assistiram o mesmo filme* e `SCRUM-27` – *Conectar com uma pessoa compatível*), pois foram repriorizadas em detrimento das funcionalidades centrais de autenticação, catálogo, filtros e sistema de avaliações e pela conclusão das funções principais dentro do prazo de entrega.
* **Transbordos entre Sprints:** Durante o desenvolvimento, histórias iniciadas em ciclos anteriores que demandaram maior esforço de integração entre API e interface (como `SCRUM-19`) foram transbordadas e finalizadas nas sprints subsequentes sem comprometer a entrega incremental do sistema.