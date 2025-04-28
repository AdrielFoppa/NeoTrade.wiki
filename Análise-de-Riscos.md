
## Identificação de Riscos

| ID | Descrição | Fonte |
|----|-----------|-------|
| RISK01 | Limitações na quantidade de dados disponíveis para treinamento da IA podem afetar o sistema de análises e recomendações. | Tecnologia - Software |
| RISK02 | Limitações de infraestrutura no ambiente de produção (poucos recursos computacionais disponíveis) podem causar queda, lentidão e outros problemas na plataforma dependendo do número de usuários. | Tecnologia - Hardware |
| RISK03 | Agentes maliciosos podem tentar burlar a aplicação, comprometendo a segurança, dados e carteira dos usuários. | Tecnologia - Software |
| RISK04 | Mal gerenciamento dos recursos e ambientes de produção, testes ou desenvolvimento podem ocasionar em altos custos inesperados, causando problemas com o orçamento. | Projeto - Orçamento |
| RISK05 | Mal planejamento e/ou má organização da equipe de desenvolvimento e do Scrum Master podem causar atrasos nas entregas do produto. | Projeto - Cronograma |
| RISK06 | Definição incorreta dos requisitos pode causar, na hora do desenvolvimento, problemas sérios quanto às necessidades do projeto. | Projeto - Requisitos |
| RISK07 | A saída de membros da equipe pode apresentar riscos para o desenvolvimento do projeto. | Projeto - Equipe |
| RISK08 | A criação de muitas novas moedas pode apresentar riscos, já que a plataforma teria que estar em constante atualização. | Projeto - Mercado |
| RISK09 | Uma possível desvalorização em massa das criptomoedas seria um risco, já que diminuiria os acessos à plataforma. | Projeto - Mercado |

## Análise de Riscos

| ID | Descrição | Probabilidade | Impacto | Importância |
|----|-----------|---------------|---------|-------------|
| RISK03 | Agentes maliciosos podem tentar burlar a aplicação, comprometendo a segurança, dados e carteira dos usuários. | Alta | Alto | Alta |
| RISK01 | Limitações na quantidade de dados disponíveis para treinamento da IA podem afetar o sistema de análises e recomendações. | Alta | Médio | Alta |
| RISK02 | Limitações de infraestrutura no ambiente de produção podem causar queda, lentidão e outros problemas na plataforma dependendo do número de usuários. | Média | Alto | Alta |
| RISK04 | Mal gerenciamento dos recursos e ambientes de produção, testes ou desenvolvimento podem ocasionar em altos custos inesperados, causando problemas com o orçamento. | Baixa | Alto | Média |
| RISK09 | Uma possível desvalorização em massa das criptomoedas seria um risco, já que diminuiria os acessos à plataforma. | Baixa | Alto | Média |
| RISK05 | Mal planejamento e/ou má organização da equipe podem causar atrasos nas entregas do produto. | Baixa | Médio | Baixa |
| RISK07 | A saída de membros da equipe pode apresentar riscos para o desenvolvimento do projeto. | Baixa | Médio | Baixa |
| RISK08 | A criação de muitas novas moedas pode apresentar riscos, já que a plataforma teria que estar em constante atualização. | Média | Baixo | Baixa |
| RISK06 | Definição incorreta dos requisitos pode causar problemas sérios quanto às necessidades do projeto. | Baixa | Baixo | Baixa |

## Ações de Mitigação

| ID | Descrição | Ação de Mitigação (Probabilidade) | Ação de Mitigação (Impacto) |
|----|-----------|----------------------------------|-----------------------------|
| RISK01 | Limitações na quantidade de dados disponíveis para treinamento da IA podem afetar o sistema de análises e recomendações. | Coletar uma grande quantidade de dados durante o desenvolvimento da plataforma. | Implementar sistema de recomendação incremental durante o funcionamento da plataforma. |
| RISK02 | Limitações de infraestrutura no ambiente de produção. | Escolher e preparar o ambiente de produção de maneira eficiente. | Criar mecanismos de replicação para evitar lentidão e problemas de acesso. |
| RISK03 | Agentes maliciosos podem tentar burlar a aplicação. | Implementar estratégias de segurança utilizando bibliotecas como bcrypt. | Utilizar as melhores práticas de proteção, seguindo padrões como OWASP Top10. |
| RISK04 | Mal gerenciamento dos recursos e ambientes de produção, testes ou desenvolvimento. | Estabelecer limites de uso dos ambientes. | Adaptar o gerenciamento do orçamento para possíveis impactos. |
| RISK05 | Mal planejamento e/ou má organização da equipe. | Estabelecer limites de entrega e seguir cronograma rigidamente. | Adaptar as datas de entrega conforme impactos. |
| RISK06 | Definição incorreta dos requisitos. | Definir análise minuciosa de requisitos. | Desenvolver de forma modular e escalável para melhor adaptação. |
| RISK07 | Saída de membros da equipe. | Manter um ambiente de trabalho adequado e engajador. | Desenvolver de maneira limpa e documentada para facilitar substituições. |
| RISK08 | Criação de muitas novas moedas. | Deixar a plataforma adaptável para novas moedas. | Ter um bom canal de comunicação com usuários para informar manutenções. |
| RISK09 | Desvalorização em massa das criptomoedas. | Deixar a plataforma atraente para novos usuários. | Implementar novas funcionalidades para manter usuários engajados. |

## Ações de Contingência

| ID | Descrição do Risco | Ação de Contingência |
|----|---------------------|----------------------|
| RISK01 | Limitações na quantidade de dados disponíveis para treinamento da IA. | Coletar dados durante o uso da plataforma para incrementar a IA. |
| RISK02 | Limitações de infraestrutura no ambiente de produção. | Implementação de estratégias de escalabilidade automática. |
| RISK03 | Agentes maliciosos podem burlar a aplicação. | Incluir testes de segurança recorrentes e novas tecnologias de segurança. |
| RISK04 | Mal gerenciamento dos recursos. | Definir limite de orçamento para cada ambiente específico. |
| RISK05 | Mal planejamento da equipe. | Alterar os prazos do cronograma. |
| RISK06 | Definição incorreta dos requisitos. | Plano de redistribuição de tarefas. |
| RISK07 | Saída de membros da equipe. | Documentação de todo o desenvolvimento do projeto. |
| RISK08 | Criação de muitas novas moedas. | Criar um módulo de integração flexível para adição de novas moedas. |
| RISK09 | Desvalorização das criptomoedas. | Criação de novas funcionalidades atraentes. |
