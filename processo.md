# Processo de Desenvolvimento Ágil

**Composição da Equipa de Desenvolvimento:**
* **Helmer Chingunde:** Scrum Master & Developer
* **Mário Pereira:** Product Owner & Developer

---

### 1. Valores do Grupo (Actividade 1)

Com base no Manifesto para o Desenvolvimento Ágil de Software e nos seus 12 princípios orientadores, o grupo estabeleceu as seguintes decisões concretas para orientar o desenvolvimento da Caderneta Digital do Coordenador de Turno:

| **Valor do Manifesto Ágil** | **Decisão Concreta do Grupo** | **O que continua a ter valor** |
| :--- | :--- | :--- |
| **1. Indivíduos e interações mais que processos e ferramentas** | Promover a comunicação directa e constante entre o Scrum Master e o Product Owner, bem como realizar reuniões curtas entre os desenvolvedores e demonstrações frequentes ao Product Owner para esclarecer dúvidas e validar a interface da Caderneta Digital. | Processos estruturados (como o fluxo Git por ramos e Pull Requests) e ferramentas de gestão (GitHub Projects) continuam a ter grande valor para manter a organização, o histórico do código e o acesso ao trabalho. |
| **2. Software em funcionamento mais que documentação abrangente** | Dar prioridade à entrega de incrementos utilizáveis da Caderneta Digital a cada Sprint (por exemplo, disponibilizar os módulos funcionais de gestão de alunos e registo de ocorrências), permitindo testar e utilizar a aplicação antecipadamente. | A documentação técnica (como o modelo de dados, o manual do utilizador e a documentação dos requisitos) continua a ter valor para assegurar a sustentabilidade, manutenção e avaliação do projecto. |
| **3. Colaboração com o cliente mais que negociação de contratos** | Envolver o coordenador de turno ao longo de todo o desenvolvimento através das revisões de Sprint, ajustando as histórias de utilizador e prioridades consoante as suas necessidades reais. | Ter um alinhamento inicial claro de requisitos e restrições do projecto. |
| **4. Responder a mudanças mais que seguir um plano** | Manter a flexibilidade no Product Backlog, permitindo reordenar issues ou ajustar requisitos da Caderneta Digital a cada planeamento de Sprint quando forem identificadas melhorias ou novos cenários operacionais. | Um plano geral inicial e planeamento de Sprints são essenciais para dar direcção, ritmo sustentável e estimativa de prazos ao projecto. |

### Análise do Conceito "Mais do que" vs. "Em vez de"

A declaração de valores do Manifesto Ágil enfatiza explicitamente que, embora haja valor nos itens à direita, valoriza-se **mais** os itens à esquerda. É fundamental compreender que **"mais do que" não significa "em vez de".** O Manifesto não rejeita nem invalida a documentação, os processos, a definição contratual ou o planeamento. Em vez disso, estabelece uma prioridade operacional em caso de conflito ou alocação de esforço.

---

### 2. Equipa e Responsabilidades no Scrum (Actividade 2)

Segundo o Scrum Guide 2020, a equipa Scrum é uma unidade coesa de profissionais focada num único objetivo de cada vez: o Objectivo do Produto. Na Caderneta Digital, a equipa é composta por dois membros, acumulando as responsabilidades especificadas:

| **Membro** | **Responsabilidade no Scrum** | **Tarefas Concretas no Projecto** |
| :--- | :--- | :--- |
| **Helmer** | Scrum Master & Developer | • Como Scrum Master: Assegurar o cumprimento e compreensão do Scrum Guide 2020; promover a eficácia da equipa; remover impedimentos; gerir a realização dos 5 eventos Scrum no GitHub; apoiar o PO na gestão do backlog.<br>• Como Developer: Construir o Sprint Backlog; programar os módulos da Caderneta Digital; garantir conformidade com a Definição de Pronto; efetuar code reviews (PRs) e testes de integração. |
| **Mário** | Product Owner & Developer | • Como Product Owner: Maximizar o valor da Caderneta Digital; definir e comunicar o Objectivo do Produto; criar, ordenar e refinar issues no Product Backlog; assegurar a transparência do backlog; representar os requisitos do coordenador de turno.<br>• Como Developer: Selecionar e estimar tarefas no Sprint Planning; codificar módulos da aplicação; submeter ramos no Git; realizar revisões de código ao trabalho do colega; aderir à Definição de Pronto. |

### Análise Conceptual: Responsabilidades (Accountabilities) vs. Papéis (Roles)

A substituição do termo "papéis" por **"responsabilidades" (accountabilities)** no Scrum Guide 2020 elimina a rigidez de cargos e silos funcionais, focando toda a equipa na prestação coletiva de contas pela entrega de valor a cada Sprint. Em vez de criar divisões estritas de tarefas, este enquadramento garante a flexibilidade para acumular a gestão do produto ou do processo com a engenharia de software, permitindo que o Scrum Master e o Product Owner atuem em pleno como Developers na concepção do projecto sem qualquer conflito estrutural.

---1/01/2027

### 3. Eventos (Actividade 3)

| Evento | Propósito | Participantes | Máximo (sprint de 1 mês) | Duração escolhida | O que sai |
|---|---|---|---|---|---|
| Sprint | Criar um incremento útil; contém os outros eventos | Toda a equipa | 1 mês | 4 dias | Incremento |
| Sprint Planning | Decidir porquê, o quê e como | Toda a equipa | 8 horas | 30 minutos | Objectivo e Lista da Sprint |
| Daily Scrum | Verificar o progresso e adaptar o plano | Developers | 15 minutos | 10 minutos, por escrito | Plano do dia e impedimentos |
| Sprint Review | Mostrar o resultado e decidir o que vem a seguir | Equipa e partes interessadas | 4 horas | 20 minutos | Lista do Produto ajustada |
| Retrospective | Melhorar a forma de trabalhar | Toda a equipa | 3 horas | 15 minutos | Acções de melhoria |

**Justificação:** as sprints são curtas e a equipa tem apenas duas pessoas, por isso os eventos duram menos que o máximo. A reunião diária é escrita no ficheiro da sprint, porque nem sempre estamos disponíveis à mesma hora. Devido a problemas com as datas, as sprints finais foram encurtadas para cerca de 2 dias, para entregar a 10 de Janeiro.

---

### 4. Objectivo do Produto e Definição de Pronto (Actividade 4)

**Objectivo do Produto:** permitir ao coordenador de turno registar, acompanhar e consultar as ocorrências e medidas dos alunos num único local, com acesso protegido.

**Objectivo da Sprint 1:** preparar o repositório e o quadro Kanban para organizar o trabalho do grupo. (Escrito depois da sprint.)

**Definição de Pronto:** um item está pronto quando:
- cumpre os critérios de aceitação;
- foi revisto e aprovado pelo outro membro;
- entrou na `main` através de um pull request;
- se for código, foi testado e não impede o funcionamento do resto;
- a documentação foi actualizada e a issue fechada.

**Porque cada artefacto tem um compromisso:** o compromisso torna o progresso mensurável e transparente. A Lista do Produto tem o Objectivo do Produto, a Lista da Sprint tem o Objectivo da Sprint e o Incremento tem a Definição de Pronto.

**Item que não cumpre a Definição de Pronto:** não faz parte do Incremento nem é apresentado como concluído na Review. Volta à Lista do Produto para ser reavaliado.

