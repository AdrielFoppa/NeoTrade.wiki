#### Segundo fator
- **Dados de entrada:** Solicitação de autenticação multifator
- **Passos:**
  1. O sistema solicita um segundo fator de autenticação.
  2. Cliente recebe código por SMS, e-mail ou app autenticador.
  3. Cliente insere o código e confirma.
- **Dados de saída:** Resposta de autenticação (sucesso ou falha)

#### Autenticação Multifator
- **Dados de entrada:** Código de autenticação
- **Passos:**
  1. Cliente insere o código recebido.
  2. Sistema valida se o código é correto.
  3. Se correto, acesso liberado.
- **Dados de saída:** Acesso validado ou erro de autenticação

#### Confere dados
- **Dados de entrada:** Credenciais do cliente e autenticação
- **Passos:**
  1. Sistema valida se credenciais e autenticação estão corretas.
  2. Libera acesso ao cliente.
- **Dados de saída:** Confirmação de acesso ou erro

#### Acessa carteira do cliente
- **Dados de entrada:** Dados do cliente validado
- **Passos:**
  1. Sistema acessa a carteira digital do cliente.
  2. Exibe saldo e transações recentes.
- **Dados de saída:** Dados da carteira do cliente

#### Criar nova carteira
- **Dados de entrada:** Dados do novo cliente
- **Passos:**
  1. Sistema gera uma nova carteira digital.
  2. Associa a carteira ao cliente.
  3. Define saldo inicial (se aplicável).
- **Dados de saída:** Nova carteira criada e associada

#### Ver recomendações por IA
- **Dados de entrada:** Histórico de transações e perfil do cliente
- **Passos:**
  1. Sistema analisa dados do cliente.
  2. Gera recomendações baseadas em tendências e perfil.
  3. Exibe sugestões ao cliente.
- **Dados de saída:** Sugestões de compra e venda personalizadas

#### Recomendar com Inteligência Artificial
- **Dados de entrada:** Dados do mercado e comportamento do cliente
- **Passos:**
  1. Sistema usa IA para identificar oportunidades.
  2. Apresenta recomendações ao cliente.
- **Dados de saída:** Sugestões de compra e venda personalizadas

#### Processar valores
- **Dados de entrada:** Pedido aprovado e valores transacionados
- **Passos:**
  1. Sistema processa a transação.
  2. Deduz saldo do cliente/completa venda.
  3. Calcula taxas.
- **Dados de saída:** Valores processados e saldo atualizado

#### Atualizar preços de moeda do pedido
- **Dados de entrada:** Dados do pedido e cotação atual
- **Passos:**
  1. Sistema atualiza o preço da moeda.
  2. Confirma se há variação significativa antes da compra.
- **Dados de saída:** Pedido atualizado

#### Atualizar carteira do cliente
- **Dados de entrada:** Valores da transação concluída
- **Passos:**
  1. Sistema atualiza a carteira com novos valores.
  2. Exibe saldo atualizado.
- **Dados de saída:** Nova carteira com valores corrigidos