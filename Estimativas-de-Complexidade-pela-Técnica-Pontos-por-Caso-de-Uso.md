| UC-01 | Visualizar Ativos | Pontos |
|:------|:------------------|:-------|
| **Tipo de interação:** | Complexa, já que o usuário interage com a aplicação, visualizando as informações solicitadas. | 3 |
| **Regras de Negócio:** | Média, já que 3 regras envolvem esse caso de uso: Usuário estar autenticado, Usuário tem ativos cadastrados, Redirecionamento se usuário não tem ativos. | 2 |
| **Entidades:** | Simples, já que a única entidade envolvida é o ativo. | 1 |
| **Tipo de manipulação:** | Simples, já que ocorre apenas a leitura de dados (visualização de ativos). | 1 |

| UC-02 | Visualizar Ativos Disponíveis | Pontos |
|:------|:------------------------------|:-------|
| **Tipo de interação:** | Complexa, média e simples, pois o usuário visualiza dados de ativos via API de mercado. | 6 |
| **Regras de Negócio:** | Média, com 3 regras: Usuário autenticado, listagem de ativos via API externa, mensagem de erro se API indisponível. | 2 |
| **Entidades:** | Simples, já que a única entidade envolvida é o ativo. | 1 |
| **Tipo de manipulação:** | Simples, leitura de dados. | 1 |

| UC-03 | Vender Ativos | Pontos |
|:------|:--------------|:-------|
| **Tipo de interação:** | Complexa, média e simples, pois o usuário interage para vender ativos pela API de criptomoedas. | 6 |
| **Regras de Negócio:** | Complexa, com 5 regras: Autenticação, disponibilidade da API, venda apenas de ativos próprios, escolha entre manual ou programada, atualização automática do saldo. | 3 |
| **Entidades:** | Simples, apenas ativos. | 1 |
| **Tipo de manipulação:** | Complexa, pois atualiza lista de ativos e saldo. | 3 |

| UC-04 | Acesso ao LLM Especializado | Pontos |
|:------|:----------------------------|:-------|
| **Tipo de interação:** | Complexa, média e simples, o usuário interage com a UI e a API externa de IA. | 6 |
| **Regras de Negócio:** | Média, 3 regras: Usuário autenticado, autorização de acesso ao LLM, disponibilidade da API. | 2 |
| **Entidades:** | Simples, mensagem. | 1 |
| **Tipo de manipulação:** | Simples, apenas leitura de mensagens do LLM. | 1 |

| UC-05 | Análises de Mercado em Tempo Real | Pontos |
|:------|:----------------------------------|:-------|
| **Tipo de interação:** | Complexa, o usuário acessa análises e escolhe criptomoeda para receber resultados em tempo real. | 3 |
| **Regras de Negócio:** | Média, 3 regras: Usuário autenticado, fornecimento de análises via IA, disponibilidade dos modelos. | 2 |
| **Entidades:** | Simples, análise detalhada. | 1 |
| **Tipo de manipulação:** | Simples, apenas leitura das informações geradas. | 1 |

| UC-06 | Autenticação do Usuário | Pontos |
|:------|:------------------------|:-------|
| **Tipo de interação:** | Complexa, média e simples, o usuário envia dados para autenticação usando APIs OAuth. | 6 |
| **Regras de Negócio:** | Média, 2 regras: Autenticação em dois fatores e verificação de dados corretos. | 2 |
| **Entidades:** | Simples, usuário. | 1 |
| **Tipo de manipulação:** | Simples, leitura e validação de informações de autenticação. | 1 |

| UC-07 | Cadastro de Clientes | Pontos |
|:------|:---------------------|:-------|
| **Tipo de interação:** | Complexa, média e simples, o usuário cadastra informações que são enviadas para APIs OAuth. | 6 |
| **Regras de Negócio:** | Média, 3 regras: Preenchimento do cadastro, validação de dados, geração automática de carteira. | 2 |
| **Entidades:** | Simples, usuário. | 1 |
| **Tipo de manipulação:** | Médio, pois cria novos dados. | 2 |

| UC-08 | Comprar Ativos | Pontos |
|:------|:--------------|:-------|
| **Tipo de interação:** | Complexa, média e simples, o usuário seleciona ativos para compra por meio de API externa. | 6 |
| **Regras de Negócio:** | Complexa, 6 regras: Autenticação, listagem via API, erro se API falhar, atualização da carteira, validação de saldo, confirmação de compra em caso de flutuação de preço. | 3 |
| **Entidades:** | Simples, ativos. | 1 |
| **Tipo de manipulação:** | Complexa, pois atualiza dados financeiros. | 3 |


| Caso de Uso | Tipo de Interação | Regras de Negócio | Entidades | Tipo de Manipulação | PNA | C | PA | DA | PUC |
|-------------|-------------------|-------------------|-----------|---------------------|-----|---|----|----|-----|
| UC-01 Visualizar Ativos | Complexa | Média (3 regras) | Simples (ativo) | Simples (leitura de dados) | 7 | 1 | 7 | 18 | 3,5 |
| UC-02 Visualizar Ativos Disponíveis | Complexa, média e simples | Média (3 regras) | Simples (ativo) | Simples (leitura de dados) | 10 | 1 | 10 | 18 | 5 |
| UC-03 Vender Ativos | Complexa, média e simples | Complexa (5 regras) | Simples (ativo) | Complexa (atualização de dados) | 13 | 1 | 13 | 18 | 6,5 |
| UC-04 Acesso ao LLM Especializado | Complexa, média e simples | Média (3 regras) | Simples (mensagem) | Simples (leitura) | 10 | 1 | 10 | 18 | 5 |
| UC-05 Análises de Mercado em Tempo Real | Complexa | Média (3 regras) | Simples (análise detalhada) | Simples (leitura) | 7 | 1 | 7 | 18 | 3,5 |
| UC-06 Autenticação do Usuário | Complexa, média e simples | Média (2 regras) | Simples (usuário) | Simples (leitura e validação) | 10 | 1 | 10 | 18 | 5 |
| UC-07 Cadastro de Clientes | Complexa, média e simples | Média (3 regras) | Simples (usuário) | Médio (criação de dados) | 11 | 1 | 11 | 18 | 5,5 |
| UC-08 Comprar Ativos | Complexa, média e simples | Complexa (6 regras) | Simples (ativos) | Complexa (atualização de dados) | 13 | 1 | 13 | 18 | 6,5 |

##  **Estimativas de Esforço, Prazo e Custos**

De acordo com os dados de complexidade apontados anteriormente, conclui-se que seriam necessárias 810 horas totais, o que seria equivalente a, aproximadamente, 26 dias.  
Dito isso, pode-se estimar um prazo de 3 meses para conclusão do projeto.  
Já quanto aos custos, estimam-se cerca de R$ 72.800.

