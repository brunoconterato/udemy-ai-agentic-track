# Assignment — Sidekick Agent

## Objetivo

Desenvolva o **Sidekick**, um assistente pessoal autônomo capaz de receber uma tarefa e seus critérios de sucesso, planejar a execução, utilizar ferramentas reais e verificar o resultado. O usuário define o que significa sucesso. O Sidekick decide como executar o trabalho, quando pedir ajuda e o que corrigir dentro dos limites disponíveis.

## Funcionalidades esperadas

### Interação e acompanhamento

- Ofereça uma interface web de conversa em que o usuário possa informar separadamente a **tarefa** e os **critérios de sucesso**, iniciar a execução e consultar o resultado e a avaliação.
- Em tarefas com várias etapas, crie e atualize um **plano de tarefas (Todo List)**. Mostre o progresso durante a execução, distinguindo itens pendentes, em andamento e concluídos.
- Preserve o contexto da conversa, o plano e o trabalho já realizado entre ações, pausas e novas tentativas. Interprete referências como “daqui a um mês” com base na data atual.

### Ferramentas e ações

Escolha e combine os recursos necessários para cada pedido.

- **Pesquisa** — buscar informações na web e consultar a Wikipédia.
- **Navegação** — abrir um navegador real, interagir com páginas e consultar informações atuais. Mantenha a janela disponível entre ações para que o usuário acompanhe a navegação e a tarefa continue do ponto em que parou.
- **Arquivos** — ler, criar e atualizar arquivos na área de trabalho do agente, inclusive relatórios em Markdown.
- **Notificação push** — enviar ao usuário a mensagem solicitada após sua aprovação.

### Intervenção humana

- **Aprovação de envio.** Antes de enviar uma notificação push, pause e mostre a mensagem proposta. Envie somente com aprovação. Se o usuário recusar, respeite a decisão e não envie a mensagem.
- **Pedido de ajuda.** Quando depender de informação ou intervenção do usuário, explique o que falta e aguarde a resposta ou a ação necessária.
- Nos dois casos, indique na interface que a tarefa está pausada e permita retomá-la com o contexto preservado. Uma pausa deixa a tarefa em aberto.

### Proteção de dados e limites

- Oculte endereços de e-mail e números de cartão de crédito ao tratar dados pessoais. Use dados fictícios para testar essa proteção.
- Se uma ferramenta falhar, considere a falha ao decidir como prosseguir. Tente outra abordagem quando possível ou informe o impedimento.
- Limite a execução do agente a **30 chamadas ao modelo**. Ao atingir o limite, interrompa novas chamadas e informe o que ficou pendente, se houver.

### Avaliação e novas tentativas

Verifique o resultado de cada tentativa considerando o pedido, os critérios de sucesso, as ações realizadas e a resposta produzida. Apresente a decisão e uma justificativa concreta, como “Ainda falta comparar os preços das três opções”.

- Se os critérios forem atendidos, apresente o resultado e encerre a tarefa.
- Se faltar uma contribuição do usuário, solicite ajuda antes de prosseguir.
- Se houver algo a corrigir de forma autônoma, use o feedback para tentar novamente, respeitando o limite de chamadas e o máximo de **três tentativas no total**.
- Se as tentativas acabarem sem sucesso, apresente o resultado disponível e indique quais critérios ficaram pendentes.

## Exemplos de utilização

### Pesquisa de voos

**Tarefa** — Encontre um voo de ida e volta de Nova York para Londres, com partida daqui a cerca de um mês e retorno uma semana depois. Priorize o preço e, em seguida, a duração total. Se possível, evite itinerários com duas ou mais escalas. Salve as três melhores opções em `flights.md` e envie uma notificação push com a melhor opção e seu preço.

**Critérios de sucesso** — O arquivo contém três opções específicas, com companhia aérea, horários, preços e duração, e destaca a recomendação. A mensagem aprovada corresponde à primeira opção do arquivo.

**Durante a execução** — Acompanhe a pesquisa e a comparação no plano. Na pausa, confira a mensagem antes de aprovar. Ao final, abra o arquivo e compare a recomendação com a notificação recebida e a avaliação apresentada.

### Outras tarefas

| Pedido | Como verificar o resultado |
| --- | --- |
| Acesse o [Hacker News](https://news.ycombinator.com/) e informe o título da notícia no topo da página. | O título corresponde ao primeiro item no momento da consulta. |
| Pesquise quem ganhou o Nobel de Física de 2023 e envie um resumo curto por push. | A mensagem identifica os premiados e o motivo do prêmio. O envio aguarda aprovação. |
| Pesquise três fornecedores de uma tecnologia à minha escolha. | Se a tecnologia não foi informada, o assistente pergunta qual é. Após a resposta, apresenta três fornecedores com preços, características e fontes. |
| Compare três plataformas para execução de modelos de IA, salve um relatório em Markdown e me avise por push ao terminar. | O relatório compara preços, vantagens e desvantagens e recomenda uma opção. O aviso é enviado após aprovação. |

Como variação do pedido de ajuda, imagine uma pesquisa no Expedia que exija login, CAPTCHA ou autenticação de dois fatores. O usuário pode concluir essa etapa no navegador e avisar o Sidekick para continuar.

## Critérios de conclusão

Demonstre uma tarefa de várias etapas com ferramentas reais. Use cenários complementares para verificar as condições que não ocorrerem nessa execução.

- [ ] O usuário consegue informar o pedido e os critérios e acompanhar o plano até a avaliação final.
- [ ] A pesquisa web, a consulta à Wikipédia, a navegação contínua e a leitura e escrita de arquivos funcionam com dados reais.
- [ ] Uma notificação aprovada chega com o conteúdo exibido. Uma mensagem recusada não é enviada.
- [ ] Após um pedido de ajuda, a resposta do usuário permite continuar o trabalho já iniciado.
- [ ] E-mails e números de cartão fictícios ficam ocultos.
- [ ] Após uma falha de ferramenta, o agente tenta outra abordagem ou explica o impedimento.
- [ ] Um resultado incompleto gera uma correção orientada pelo feedback. Um resultado satisfatório encerra a tarefa.
- [ ] Os limites de chamadas e tentativas são respeitados, com indicação das pendências quando o objetivo não é alcançado.

## Sugestões técnicas opcionais

A arquitetura, as bibliotecas e os serviços ficam a seu critério.

- **LangChain e LangGraph** — considere `create_agent`, `InMemorySaver` e, conforme a necessidade, `TodoListMiddleware`, `PIIMiddleware`, `ModelCallLimitMiddleware` e `HumanInTheLoopMiddleware`.
- **Interface e integrações** — Gradio para a interface, Playwright para navegação, Serper para busca e Pushover para notificações. Se usar MCP, sessões persistentes podem ajudar a preservar o contexto.
- **Testes adicionais** — experimente a proteção de dados também nos resultados das ferramentas. Para praticar aprovação, edição e rejeição, simule o pedido “Agende uma reunião com Sam na sexta-feira”. O agendamento é um exercício opcional.
