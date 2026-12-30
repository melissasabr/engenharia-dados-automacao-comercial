# Engenharia de Dados e IA Aplicada à Otimização Comercial | Dados Reais

**Automação de processos, agentes de IA, SQL e Power BI aplicados à análise da qualidade do atendimento, eficiência operacional e conversão comercial.**

**Tipo de projeto:** Estudo aplicado de Engenharia de Dados, Inteligência Artificial e Inteligência de Negócios.

**Cenário de aplicação:** Operação real de comércio digital, com atendimento e comercialização de produtos.

**Metodologia:** Comparação exploratória de três modelos de atendimento: manual, chatbot determinístico e agente de inteligência artificial.

**Ciclo planejado:** 15 dias, divididos em três fases de cinco dias.

**Status:** Em desenvolvimento — levantamento histórico, definição de indicadores e estruturação da linha de base.

## 1. Contexto e problema de negócio

Operações de comércio digital que recebem interessados por canais digitais podem perder oportunidades comerciais devido à demora nas respostas, à falta de padronização das informações, à dificuldade de apresentar produtos adequadamente e à ausência de continuidade no atendimento.

Quando um potencial cliente precisa aguardar por informações sobre preço, características, disponibilidade, compatibilidade ou entrega, existe o risco de interrupção da conversa e de perda de interesse na compra.

Sem dados estruturados, torna-se difícil identificar:

- Quanto tempo a operação leva para responder ao primeiro contato.
- Quais são as dúvidas mais frequentes dos interessados.
- Se as respostas fornecidas são claras, completas e adequadas.
- Quantos leads continuam a conversa após o primeiro atendimento.
- Quantos contatos avançam para pedidos e vendas.
- Quais são os principais motivos registrados para a não conversão.
- Como a origem dos contatos e as campanhas de tráfego pago se relacionam com os resultados comerciais.
- Qual modelo de atendimento apresenta melhor equilíbrio entre qualidade, velocidade, conversão e custo operacional.

Este projeto propõe uma investigação aplicada para avaliar como diferentes modelos de atendimento influenciam a experiência dos interessados e os resultados comerciais.

A intenção não é presumir que a inteligência artificial seja sempre a melhor solução, mas comparar abordagens distintas utilizando indicadores definidos, dados observáveis e critérios transparentes.

## 2. Objetivo

Desenvolver e documentar uma solução de Engenharia de Dados e Inteligência de Negócios para investigar o desempenho de diferentes modelos de atendimento comercial, avaliando sua relação com a experiência do cliente, a continuidade das conversas e a conversão em pedidos e vendas.

### Objetivos específicos

- Levantar e organizar o histórico disponível de contatos, perguntas, atendimentos, pedidos e vendas.
- Identificar os principais assuntos, dúvidas e necessidades dos interessados.
- Definir indicadores para avaliar velocidade, qualidade e continuidade do atendimento.
- Estruturar a coleta de eventos do processo comercial.
- Integrar canais digitais a fluxos de automação por meio de APIs e webhooks.
- Armazenar e consultar dados estruturados com PostgreSQL.
- Construir indicadores operacionais e comerciais com SQL e Power BI.
- Comparar atendimento manual, chatbot determinístico e agente de IA.
- Avaliar a relação entre origem dos leads, campanhas, atendimento e conversão.
- Comparar custos, limitações, riscos e benefícios de cada abordagem.
- Elaborar conclusões e recomendações técnicas e comerciais fundamentadas nos dados observados.

## 3. Proposta de arquitetura

### Fluxo de dados e inteligência de negócios

Canais e registros comerciais → n8n → PostgreSQL → Power BI.

### Camada de inteligência artificial

n8n → Agente de IA / LLM → Contexto, base de conhecimento, ferramentas e regras de negócio autorizadas.

### Tecnologias e competências envolvidas

| Camada | Tecnologias e recursos |
|---|---|
| Automação e integração | n8n, APIs REST, webhooks e tratamento de erros |
| Banco de dados | PostgreSQL, SQL e modelagem relacional |
| Engenharia de dados | Coleta, organização, transformação, validação e qualidade dos dados |
| Inteligência de Negócios | Power Query, modelagem dimensional e DAX |
| Inteligência artificial | LLMs, engenharia de prompts, contexto e uso controlado de ferramentas |
| Governança | LGPD, controle de acesso e proteção de dados |

**Observação:** a arquitetura representa o desenho técnico planejado. Os componentes e suas funcionalidades serão documentados conforme forem implementados, testados e validados.

## 4. Metodologia de comparação

A investigação será organizada em três fases consecutivas, com cinco dias planejados para cada modelo de atendimento.

O histórico disponível será analisado para construir a linha de base e compreender o comportamento comercial anterior ao experimento.

A comparação é exploratória. Períodos consecutivos não eliminam fatores externos, como sazonalidade, campanhas, alterações de demanda, disponibilidade de produtos e diferenças no perfil dos leads. Essas variáveis serão consideradas na interpretação dos resultados.

### Fase 1 — Diagnóstico e linha de base: atendimento manual (dias 1 a 5)

Levantamento dos registros históricos e acompanhamento do atendimento manual para estabelecer uma referência inicial.

Atividades previstas:

- Organização do histórico de perguntas e conversas disponíveis.
- Identificação das principais dúvidas e solicitações dos interessados.
- Classificação dos assuntos e das etapas de atendimento.
- Levantamento dos tempos de resposta, quando houver registros temporais confiáveis.
- Identificação das origens dos contatos e das campanhas, quando disponíveis.
- Relacionamento dos contatos com pedidos e vendas, quando os registros permitirem.

Indicadores previstos:

- Volume de leads recebidos.
- Tempo médio e mediano da primeira resposta.
- Percentual de contatos que receberam resposta.
- Principais categorias de dúvidas.
- Continuidade das conversas.
- Pedidos realizados.
- Vendas concluídas.
- Taxa de conversão, quando houver dados suficientes para relacionar contatos e vendas.
- Ticket médio, faturamento e margem, quando disponíveis.

### Fase 2 — Chatbot determinístico (dias 6 a 10)

Avaliação de um fluxo automatizado baseado em regras, condições e caminhos predefinidos.

Funcionalidades previstas:

- Respostas automáticas para perguntas frequentes.
- Coleta estruturada de informações.
- Identificação de intenções e categorias de dúvidas por regras.
- Apresentação padronizada de produtos e informações autorizadas.
- Consulta a informações disponíveis, como preços e disponibilidade, conforme integração implementada.
- Encaminhamento para atendimento humano quando necessário.

Hipótese de análise: a padronização das respostas e a redução do tempo de espera podem melhorar a eficiência do atendimento e favorecer a continuidade das conversas e a conversão comercial.

### Fase 3 — Agente de inteligência artificial (dias 11 a 15)

Avaliação de um agente baseado em modelo de linguagem, com contexto conversacional e acesso controlado a ferramentas autorizadas.

Funcionalidades previstas:

- Interpretação de mensagens em linguagem natural.
- Identificação da intenção do interessado.
- Compreensão contextual das dúvidas.
- Consulta às informações disponíveis e autorizadas sobre os produtos.
- Apresentação de informações e descrições contextualizadas.
- Condução da conversa de acordo com as necessidades identificadas.
- Encaminhamento para atendimento humano em situações que exijam intervenção.

O agente deverá respeitar regras de negócio, não inventar preços, disponibilidade ou características de produtos e não executar ações sem autorização.

Hipótese de análise: a capacidade de interpretar perguntas variadas e fornecer respostas contextualizadas pode trazer benefícios adicionais em relação ao chatbot determinístico. Esses benefícios serão avaliados considerando qualidade, velocidade, conversão, custos, riscos e necessidade de supervisão.

## 5. Indicadores de desempenho (KPIs)

Os indicadores serão organizados em quatro dimensões:

| Dimensão | Indicadores |
|---|---|
| Eficiência operacional | Tempo de primeira resposta, tempo de atendimento, percentual de respostas e taxa de intervenção humana |
| Qualidade do atendimento | Adequação, clareza e completude das respostas; resolução de dúvidas; necessidade de correção |
| Conversão comercial | Leads recebidos, continuidade das conversas, pedidos realizados, vendas concluídas e taxa de conversão |
| Viabilidade financeira | Ticket médio, faturamento, margem, custo por atendimento, investimento em anúncios e ROI, quando mensurável |

A análise das campanhas de tráfego pago considerará investimento, origem dos contatos e resultados comerciais disponíveis. O objetivo será investigar a relação entre aquisição de leads, atendimento e conversão, sem atribuir automaticamente às campanhas ou ao modelo de atendimento resultados que possam ter outras explicações.

**Critério de análise:** cada indicador deverá possuir definição, regra de cálculo, período de referência e fonte de dados documentados. O projeto distinguirá contatos, pedidos, vendas e receita efetivamente realizada. Oportunidades não convertidas não serão contabilizadas como receita comprovadamente perdida.

## 6. Privacidade, segurança e governança de dados

O projeto considera a proteção de dados desde a concepção da arquitetura.

Princípios adotados:

- Não publicar nomes, telefones, mensagens ou outros dados pessoais de clientes.
- Utilizar dados reais em ambiente privado e controlado, mediante avaliação da base legal e das condições aplicáveis ao tratamento.
- Restringir o acesso às informações operacionais e às credenciais.
- Evitar armazenar informações pessoais desnecessárias.
- Aplicar medidas de minimização e proteção dos dados.
- Documentar procedimentos de pseudonimização e os riscos de reidentificação.
- Disponibilizar publicamente apenas informações agregadas ou adequadamente anonimizadas, quando aplicável.

**Importante:** a aplicação de hash a identificadores não garante anonimização. Dados pseudonimizados ainda podem ser considerados dados pessoais quando existe possibilidade de associação a uma pessoa.

## 7. Acompanhamento dos resultados

Os resultados serão registrados conforme cada fase for executada e validada.

| Indicador | Fase 1 — Manual | Fase 2 — Chatbot | Fase 3 — Agente de IA |
|---|---|---|---|
| Tempo de primeira resposta | Em medição | Aguardando | Aguardando |
| Qualidade das respostas | Em avaliação | Aguardando | Aguardando |
| Continuidade das conversas | Em medição | Aguardando | Aguardando |
| Taxa de conversão em pedidos | Em medição | Aguardando | Aguardando |
| Vendas concluídas | Em medição | Aguardando | Aguardando |
| Intervenção humana | Em medição | Aguardando | Aguardando |
| Custo por atendimento | A calcular | A calcular | A calcular |
| ROI | A calcular | A calcular | A calcular |

Os resultados serão apresentados como conclusões somente depois da coleta, validação e análise dos dados. Quando houver limitações na amostra ou na comparação, elas serão explicitadas.

## 8. Entregáveis previstos

- Diagnóstico do histórico comercial e do atendimento.
- Dicionário de dados e indicadores.
- Documentação da arquitetura da solução.
- Estrutura de coleta e organização dos eventos.
- Fluxos de automação e integração.
- Estrutura do banco de dados e consultas SQL.
- Modelo de dados e documentação dos indicadores.
- Dashboard de acompanhamento no Power BI.
- Critérios e cenários de avaliação da qualidade das respostas.
- Testes do chatbot determinístico e do agente de IA.
- Comparativo técnico, operacional e financeiro dos três modelos.
- Relatório final com conclusões, limitações e recomendações.

## 9. Competências técnicas em desenvolvimento

**Automação de processos:** integração de APIs REST, webhooks e orquestração de fluxos com n8n.

**Engenharia de dados:** coleta, validação, organização, transformação e modelagem de dados.

**SQL e bancos relacionais:** consultas analíticas e estruturação de dados com PostgreSQL.

**Business Intelligence:** transformação de dados, indicadores, modelagem e visualização no Power BI.

**Inteligência artificial:** integração de LLMs, desenho de agentes, contexto conversacional e avaliação de respostas.

**Governança:** privacidade, segurança, controle de acesso e avaliação de riscos.

## 10. Status do projeto

**Em desenvolvimento.**

O projeto começa pelo levantamento do histórico disponível, definição dos indicadores, estruturação da coleta e construção da linha de base. As próximas etapas serão documentadas conforme a implementação e os testes forem realizados.

Projeto independente de Engenharia de Dados e Inteligência Artificial aplicada. A operação utilizada como ambiente de estudo é real, mas informações comerciais e identidades eventualmente envolvidas serão preservadas. Resultados ainda não medidos não serão apresentados como resultados comprovados.
