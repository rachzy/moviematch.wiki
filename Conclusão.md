# 🎯 Conclusão – MovieMatch

---

## 1. Lições Aprendidas

* **Em termos de processo:** A aplicação do **Scrum** com o **Jira** mostrou a importância de planejar o trabalho em ciclos curtos. Dividir as histórias de usuário em tarefas menores, estimá-las e acompanhar o andamento no *Scrum Board* deu visibilidade ao que estava pendente, em andamento e concluído. As *sprint reviews* em vídeo ajudaram o grupo a manter o foco em entregar um incremento funcional a cada *sprint*, e a prática de seguir as cerimônias passo a passo trouxe organização ao projeto.
* **Em termos de desenvolvimento:** O trabalho em *monorepo* com **GitHub**, usando *branches* por funcionalidade e *pull requests*, permitiu integrar o trabalho de vários membros sem comprometer a *branch* principal. O uso de **Docker** padronizou o ambiente de execução, e a separação entre *frontend* (**Next.js**) e *backend* orientado a objetos (**NestJS**) deixou as responsabilidades mais claras. Testes automatizados, **Storybook** e integração e entrega contínuas aumentaram a confiança nas entregas.

---

## 2. Dificuldades Encontradas

1. **Configuração do Ambiente Docker:** Como o grupo utiliza Windows, foi necessário instalar e configurar o subsistema Linux (**WSL 2**) para conseguir executar os *containers*, o que exigiu tempo e configuração extra até o ambiente funcionar em todas as máquinas.
2. **Adaptação ao Jira:** Levamos um tempo até pegar o ritmo da ferramenta e consolidar a rotina de acompanhar o *backlog*, criar tarefas, estimar esforço e atualizar o quadro das *sprints*. Mesmo assim, o grupo sempre buscou seguir cada etapa do processo de forma correta, e a familiaridade com a ferramenta aumentou ao longo das *sprints*.

---

## 3. Considerações Finais

Ao final do projeto, o **MovieMatch** entregou o fluxo completo de cadastro e autenticação, busca e filtragem de filmes, avaliação por estrelas, histórico, perfil e sugestão de pessoas com gostos parecidos. Como melhorias futuras, o grupo vê espaço para a implementação de um algoritmo de afinidade mais sofisticado, um sistema de chat direto entre usuários conectados e notificações em tempo real.