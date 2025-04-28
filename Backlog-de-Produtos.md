## **A prioridade das histórias de usuário se dão pela ordem das próprias**


| Campo              | Descrição |
|--------------------|-----------|
| Nome               | HU01 |
| História de Usuário | Como usuário, quero poder cadastrar. |
| Fluxo Principal     | **Dado:** Usuário deve preencher o formulário.<br>**Quando:** Assim que acessa a plataforma pela primeira vez.<br>**Então:** O sistema deve exibir as informações dos ativos. |
| Fluxo Alternativo   | **Dado:** O usuário não preencheu todas as informações do formulário.<br>**Quando:** Assim que acessa a plataforma pela primeira vez.<br>**Então:** O sistema exibe um aviso informando que não preencheu as informações corretamente. |

| Campo              | Descrição |
|--------------------|-----------|
| Nome               | HU02 |
| História de Usuário | Como usuário, quero ter segurança na plataforma. |
| Fluxo Principal     | **Dado:** O usuário deve estar logado na plataforma.<br>**Quando:** Sempre que acessar a plataforma.<br>**Então:** O sistema deve garantir a segurança de todas as informações do usuário. |
| Fluxo Alternativo   | **Dado:** O usuário erra suas informações ao logar.<br>**Quando:** Sempre que acessar a plataforma.<br>**Então:** O sistema exibe um aviso informando que as credenciais estão incorretas. |

| Campo              | Descrição |
|--------------------|-----------|
| Nome               | HU03 |
| História de Usuário | Como usuário, quero poder visualizar meus ativos junto das informações de valorização e desvalorização, para identificar possíveis ações como compra e venda. |
| Fluxo Principal     | **Dado:** Usuário deve estar logado na plataforma.<br>**Quando:** Assim que efetuar o login.<br>**Então:** O sistema deve exibir as informações dos ativos. |
| Fluxo Alternativo   | **Dado:** Usuário logado, mas sem ativos.<br>**Quando:** Assim que efetuar o login.<br>**Então:** O sistema exibe uma mensagem informando que o usuário não possui ativos e redireciona para a página de compras. |

| Campo              | Descrição |
|--------------------|-----------|
| Nome               | HU04 |
| História de Usuário | Como usuário, quero visualizar opções de ativos disponíveis no mercado para efetuar compras. |
| Fluxo Principal     | **Dado:** Usuário deve estar logado à plataforma.<br>**Quando:** Acessar página de compra.<br>**Então:** O sistema deve exibir os ativos disponíveis e suas opções de compra. |
| Fluxo Excessivo     | **Dado:** API de mercado indisponível.<br>**Quando:** Acessar página de compra.<br>**Então:** O sistema exibe mensagem informando indisponibilidade temporária. |

| Campo              | Descrição |
|--------------------|-----------|
| Nome               | HU05 |
| História de Usuário | Como usuário, quero poder vender meus ativos manualmente ou mediante condições definidas, visando maior lucro. |
| Fluxo Principal     | **Dado:** Usuário deve estar logado.<br>**Quando:** Acessar página de venda.<br>**Então:** O sistema exibe ativos disponíveis para venda manual ou programada. |
| Fluxo Excessivo     | Não se aplica. |

| Campo              | Descrição |
|--------------------|-----------|
| Nome               | HU06 |
| História de Usuário | Como usuário iniciante, quero ter acesso a um LLM especializado em mercado de criptomoedas para auxílio. |
| Fluxo Principal     | **Dado:** Usuário logado.<br>**Quando:** Acessar a página do LLM.<br>**Então:** O sistema exibe chat entre usuário e o modelo. |
| Fluxo Excessivo     | **Dado:** API do LLM indisponível.<br>**Quando:** Acessar página.<br>**Então:** Exibe mensagem de indisponibilidade temporária do chat. |

| Campo              | Descrição |
|--------------------|-----------|
| Nome               | HU07 |
| História de Usuário | Como usuário, quero ter acesso a análises de mercado em tempo real geradas por IA para decisões rápidas. |
| Fluxo Principal     | **Dado:** Usuário logado acessa o painel de análises.<br>**Quando:** Seleciona uma criptomoeda para análise.<br>**Então:** O sistema exibe análises detalhadas em tempo real. |
| Fluxo Excessivo     | **Dado:** Modelos de IA indisponíveis ou lentos.<br>**Quando:** Solicita análise.<br>**Então:** Sistema informa a indisponibilidade e oferece relatórios básicos ou recentes. |
