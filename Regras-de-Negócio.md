### 📌 Tabela de Regras de Negócio  

| **ID**  | **Regra de Negócio**                                                                                  | **Casos de Uso Relacionados**                                         |
|---------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| RN01    | O usuário deve estar autenticado para acessar qualquer funcionalidade do sistema.                     | UC01, UC02, UC03, UC04, UC05, UC08                                    |
| RN02    | Apenas usuários com ativos cadastrados podem visualizar sua carteira.                                 | UC01                                                                  |
| RN03    | Se o usuário não possuir ativos na carteira, ele será redirecionado para a página de compra.          | UC01                                                                  |
| RN04    | A listagem de ativos disponíveis para compra deve ser obtida por meio de uma API externa.             | UC02, UC08                                                            |
| RN05    | Se a API externa de ativos estiver indisponível, o sistema deve exibir uma mensagem de erro.          | UC02, UC03, UC08                                                      |
| RN06    | O usuário pode vender apenas os ativos que possui na carteira.                                        | UC03                                                                  |
| RN07    | O usuário pode escolher entre venda manual ou programada ao vender ativos.                           | UC03                                                                  |
| RN08    | As transações de compra e venda devem atualizar automaticamente o saldo da carteira do usuário.       | UC03, UC08                                                            |
| RN09    | O sistema deve validar se há saldo suficiente na carteira antes de permitir uma compra.              | UC08                                                                  |
| RN10    | Se houver uma variação brusca no preço do ativo durante a compra, o sistema deve solicitar confirmação. | UC08                                                                  |
| RN11    | O sistema deve permitir que o usuário acesse um LLM especializado para obter orientações.             | UC04                                                                  |
| RN12    | Se a API do LLM estiver indisponível, o sistema deve exibir uma mensagem de erro.                     | UC04                                                                  |
| RN13    | O sistema deve fornecer análises de mercado em tempo real usando modelos de IA.                      | UC05                                                                  |
| RN14    | Se os modelos de IA estiverem indisponíveis, o sistema deve oferecer relatórios recentes.             | UC05                                                                  |
| RN15    | O usuário deve passar por autenticação com dois fatores para acessar a plataforma.                   | UC06                                                                  |
| RN16    | Se o usuário inserir credenciais incorretas ou falhar na autenticação, deve ser notificado.           | UC06                                                                  |
| RN17    | Novos usuários devem preencher um formulário de cadastro com informações pessoais e de segurança.     | UC07                                                                  |
| RN18    | O sistema deve validar os dados antes de criar a conta do usuário.                                   | UC07                                                                  |
| RN19    | O primeiro acesso do usuário deve gerar automaticamente uma carteira digital vinculada.              | UC07                                                                  |
