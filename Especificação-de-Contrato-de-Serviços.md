## Serviço Cliente
### Cliente - Descrição  
| Descrição: |                            |
|------------|----------------------------|
| Domínio    | Mercado Financeiro         |
| Taxonomia  | Serviço Entidade           |
| Operações  | + Cadastrar cliente        |

### Cliente - Esquema de Mensagens  
| << Mensagem >><br>DadosCadastroCliente |  
|----------------|
| CPF: String    |
| Nome: String   | 
| Email: String  | 
| Senha: String  | 
| Celular: String|  

### Cliente - Interface de Serviço  
| <<Interface Serviço>><br>Cliente |
|----------------------------------|
| + Cadastrar cliente<br>**Input**: DadosCadastroCliente <br> **Output**: Status: int|  

### Cliente - Políticas de serviço  
| Política        | Como                                                                 |
|----------------|----------------------------------------------------------------------|
| Autenticação   | Utilização de multifator via email e OAuth                           |
| Autorização    | Qualquer pessoa pode se cadastrar                                     |
| Criptografia   | Criptografia de senhas ao inserir no Banco de Dados.                 |
| Limites de Uso | Não há, já que o banco de dados seria escalável de acordo com a demanda. |

### Cliente - Service Level Agreements 
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99,9% do tempo                                                                         |
| Tempo de Resposta          | Não deve ultrapassar 1500ms em 99% das chamadas                                        |
| Taxa de Sucesso            | Taxa mínima de sucesso de 99,99%                                                       |
| Capacidade de processamento| 100 requisições/segundo                                                                |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |

## Serviço Carteira  
### Carteira - Descrição  
| Descrição: |                              |
|------------|------------------------------|
| Domínio    | Mercado Financeiro           |
| Taxonomia  | Serviço Entidade             |
| Operações  | + Criar nova carteira<br>+ Recuperar ativos da carteira |
### Carteira - Esquema de Mensagens
Não há esquema de mensagens

### Carteira - Interface de Serviço
| << Interface Serviço >><br>Carteira |
|----------------------------------|
| + Criar nova carteira<br>**Input**: IdCliente: string<br>**Output**: Status: int |
| + Recuperar ativos da carteira<br>**Input**: IdCliente: string<br>**Output**: Ativos: Lista<Ativos> |

### Carteira - Políticas de serviço
| Política        | Como                                               |
|----------------|----------------------------------------------------|
| Autenticação   | Necessária para todas as operações                 |
| Autorização    | Qualquer usuário logado no sistema                 |
| Criptografia   | Criptografia das mensagens para maior segurança.   |
| Limites de Uso | 5 requisições/segundo por usuário.                 |

### Carteira - Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99,999% do tempo                                                                       |
| Tempo de Resposta          | Não deve ultrapassar 500ms em 99% das chamadas                                         |
| Taxa de Sucesso            | Taxa mínima de sucesso de 99,99%                                                       |
| Capacidade de processamento| 10000 requisições/segundo                                                              |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |


## Serviço LLM
### LLM - Descrição
| Descrição: |                                                  |
|------------|--------------------------------------------------|
| Domínio    | Mercado Financeiro                               |
| Taxonomia  | Serviço Entidade                                 |
| Operações  | + Realizar conversa com LLM especializada        |

### LLM - Esquema de Mensagens
Não há esquema de mensagens

### LLM - Interface de Serviço
| <<Interface Serviço>><br>LLM |
|-----------------------------|
| + Realizar conversa com LLM especializado<br>**Input**: Prompt: string<br>**Output**: RespostaLLM: string |

### LLM - Política de Serviço
| Política        | Como                                                                 |
|----------------|----------------------------------------------------------------------|
| Autenticação   | Utilização de multifator via email e OAuth                           |
| Autorização    | Qualquer pessoa pode se cadastrar                                     |
| Criptografia   | Criptografia de senhas ao inserir no Banco de Dados.                 |
| Limites de Uso | Não há, já que o banco de dados seria escalável de acordo com a demanda. |

### LLM - Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99,9% do tempo                                                                         |
| Tempo de Resposta          | Não deve ultrapassar 1500ms em 99% das chamadas                                        |
| Taxa de Sucesso            | Taxa mínima de sucesso de 99,99%                                                       |
| Capacidade de processamento| 100 requisições/segundo                                                                |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |

## Serviço Ativo
### Ativo - Descrição
| Descrição: |                                                                 |
|------------|-----------------------------------------------------------------|
| Domínio    | Mercado Financeiro                                              |
| Taxonomia  | Serviço Entidade                                                |
| Operações  | + Visualizar ativos<br>+ Visualizar ativos disponíveis<br>+ Recuperar ativos disponíveis para compra<br>+ Verificar cotação atual |

### Ativo - Esquema de Mensagens
Não há esquema de mensagens

### Ativo - Interface de Serviço
| <<Interface Serviço>><br>Ativo |
|--------------------------------|
| + Visualizar ativos<br>**Input**: IdCliente: string<br>**Output**: Ativos: Lista<Ativos> |
| + Visualizar ativos disponíveis<br>**Input**: IdCliente: string<br>**Output**: AtivosDisponíveis: Lista<Ativos> |
| + Recuperar ativos disponíveis para compra<br>**Input**: IdCliente: string<br>**Output**: AtivosDisponíveis: Lista<Ativos> |
| + Verificar cotação atual<br>**Input**: IdAtivo: int<br>**Output**: Valor: int |

### Ativo - Política de Serviço
| Política        | Como                                                             |
|----------------|------------------------------------------------------------------|
| Autenticação   | Necessária para todas as operações                               |
| Autorização    | Qualquer usuário logado no sistema                               |
| Criptografia   | Criptografia das mensagens para maior segurança.                 |
| Limites de Uso | 100 requisições/segundo por usuário.                             |

### Ativo - Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99,9999% do tempo                                                                       |
| Tempo de Resposta          | Não deve ultrapassar 100ms em 99% das chamadas                                         |
| Taxa de Sucesso            | Taxa mínima de sucesso de 99,99%                                                       |
| Capacidade de processamento| 10000 requisições/segundo                                                              |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |

## Serviço Negociar Ativos
### Negociar Ativos - Descrição
| Descrição: |                                                                 |
|------------|-----------------------------------------------------------------|
| Domínio    | Mercado Financeiro                                              |
| Taxonomia  | Serviço Tarefa                                                  |
| Operações  | + Vender ativos<br>+ Verificar saldo<br>+ Atualizar saldo<br>+ Comprar ativos |

### Negociar Ativos - Esquema de Mensagens
| << Mensagem >><br>DadosNegociaAtivos |
|-----------------------------------|
| - Id: string                      |
| - Valor: int                      |
| - Quantidade: int                 |
| - IdCliente: string               |

| << Mensagem >><br>DadosAtualizaçãoSaldo |
|--------------------------------------|
| - NovoValor: int                     |
| - IdCliente: string                  |

### Negociar Ativos - Interface de Serviço
| << Interface Serviço >><br>Negociar Ativos |
|-----------------------------------------|
| + Vender ativos<br>**Input**: DadosNegociaAtivos<br>**Output**: Status: int |
| + Verificar saldo<br>**Input**: IdCliente: string<br>**Output**: Saldo: int |
| + Atualizar saldo<br>**Input**: DadosAtualizaçãoSaldo<br>**Output**: NovoSaldo: int |
| + Comprar ativos<br>**Input**: DadosNegociaAtivos<br>**Output**: Status: int |

### Negociar Ativos - Políticas de Serviço
| Política        | Como                                                             |
|----------------|------------------------------------------------------------------|
| Autenticação   | Necessária para todas as operações                               |
| Autorização    | Qualquer usuário logado no sistema                               |
| Criptografia   | Criptografia das mensagens para maior segurança.                 |
| Limites de Uso | 100 requisições/segundo por usuário.                             |

### Negociar Ativos - Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99,9999% do tempo                                                                      |
| Tempo de Resposta          | Não deve ultrapassar 100ms em 99% das chamadas                                         |
| Taxa de Sucesso            | Taxa mínima de sucesso de 99,99%                                                       |
| Capacidade de processamento| 10000 requisições/segundo                                                              |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |

## Serviço Recomendar com IA
### Recomendar com IA - Descrição 
| Descrição: |                                                                 |
|------------|-----------------------------------------------------------------|
| Domínio    | Mercado Financeiro                                              |
| Taxonomia  | Serviço Tarefa                                                  |
| Operações  | + Analisar mercado com IA<br>+ Recomendar com IA                |

### Recomendar com IA - Esquema de Mensagens 
Não há esquema de mensagens 

### Recomendar com IA - Interface de Serviço
| <<Interface Serviço>><br>Recomendar com IA |
|-------------------------------------------|
| + Analisar mercado com IA<br>**Input**: Ativos: Lista<Ativos><br>**Output**: Status: int |
| + Recomendar com IA<br>**Input**: IdCliente: string<br>**Output**: Ativos: Lista<Ativos> |

### Recomendar com IA - Política de Serviço
| Política        | Como                                             |
|----------------|--------------------------------------------------|
| Autenticação   | Necessária para todas as operações               |
| Autorização    | Qualquer usuário logado no sistema               |
| Criptografia   | Não há.                                          |
| Limites de Uso | 1 requisição/segundo por usuário                 |

### Recomendar com IA - Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99% do tempo                                                                           |
| Tempo de Resposta          | Não deve ultrapassar 1000ms em 90% das chamadas                                        |
| Taxa de Sucesso            | Taxa mínima de sucesso de 90%                                                          |
| Capacidade de processamento| 100 requisições/segundo                                                                |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com  resposta de até 1 dia útil               |

## Serviço Enviar Notificações
### Enviar Notificações - Descrição 
| Descrição: |                                                                 |
|------------|-----------------------------------------------------------------|
| Domínio    | Mercado Financeiro                                              |
| Taxonomia  | Serviço Utilitário                                              |
| Operações  | + Enviar informação de sistema fora do ar                       |

### Enviar Notificações - Esquema de Mensagens
Não há esquema de mensagens

### Enviar Notificações - Interface de Serviço
| << Interface Serviço >><br>Enviar Notificações |
|---------------------------------------------|
| + Enviar informação de sistema fora do ar<br>**Input**: Status: int<br>**Output**: Mensagem: string |
 
### Enviar Notificações - Políticas de Serviço 
| Política        | Como                                              |
|----------------|---------------------------------------------------|
| Autenticação   | Necessária para todas as operações                |
| Autorização    | Qualquer usuário logado no sistema                |
| Criptografia   | Não há.                                           |
| Limites de Uso | 10 requisições/segundo por usuário                |

### Enviar Notificações - Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99% do tempo                                                                           |
| Tempo de Resposta          | Não deve ultrapassar 1000ms em 90% das chamadas                                        |
| Taxa de Sucesso            | Taxa mínima de sucesso de 90%                                                          |
| Capacidade de processamento| 100 requisições/segundo                                                                |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |

## Serviço Validar Dados
### Validar Dados - Descrição 
| Descrição: |                              |
|------------|------------------------------|
| Domínio    | Mercado Financeiro           |
| Taxonomia  | Serviço Utilitário           |
| Operações  | + Conferir dados             |

### Validar Dados - Esquema de Mensagens
Não há esquemas de mensagens

### Validar Dados - Interface de Serviço
| <<Interface Serviço>><br>Validar Dados |
|----------------------------------------|
| + Conferir dados<br>**Input**: <br>DadosCadastroCliente<br>DadosNegociaAtivos<br>DadosAtualizaçãoSaldo<br>**Output**: Status: int |

### Validar Dados - Políticas de Serviço 
| Política        | Como                                              |
|----------------|---------------------------------------------------|
| Autenticação   | Necessária para todas as operações                |
| Autorização    | Qualquer usuário logado no sistema                |
| Criptografia   | Não há.                                           |
| Limites de Uso | 10 requisições/segundo por usuário                |

### Validar Dados - Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99% do tempo                                                                           |
| Tempo de Resposta          | Não deve ultrapassar 1000ms em 90% das chamadas                                        |
| Taxa de Sucesso            | Taxa mínima de sucesso de 90%                                                          |
| Capacidade de processamento| 100 requisições/segundo                                                                |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |


## Serviço Autenticar Usuário
### Autenticar Usuário - Descrição 
| Descrição: |                                               |
|------------|-----------------------------------------------|
| Domínio    | Mercado Financeiro                            |
| Taxonomia  | Serviço Utilitário                            |
| Operações  | + Autenticar usuário (multifator)             |

### Autenticar Usuário - Esquema de Mensagens 
| << Mensagem >><br>DadosAutenticação |
|----------------------------------|
| - Email: string                  |
| - Senha: string                  |

| << Mensagem >><br>DadosRetornoAutenticação |
|-----------------------------------------|
| - Token: string                         |
| - Erro?: string                         |

### Autenticar Usuário - Interface de Serviço 
| << Interface Serviço >><br>Autenticar Usuário |
|--------------------------------------------|
| + Autenticar Usuário (multifator)<br>**Input**: DadosAutenticação<br>**Output**: DadosRetornoAutenticação |

### Autenticar Usuário - Política de Serviço
| Política        | Como                                                                 |
|----------------|----------------------------------------------------------------------|
| Autenticação   | Utilização de multifator via email e OAuth                           |
| Autorização    | Qualquer pessoa pode tentar se autenticar.                           |
| Criptografia   | Criptografia de senhas ao verificar no banco de dados.                 |
| Limites de Uso | Não há, já que o banco de dados seria escalável de acrodo com a demanda|

### Autenticar Usuário -  Service Level Agreements
| SLA                        | Como                                                                                   |
|----------------------------|----------------------------------------------------------------------------------------|
| Disponibilidade            | 99,9% do tempo                                                                         |
| Tempo de Resposta          | Não deve ultrapassar 1500ms em 99% das chamadas                                        |
| Taxa de Sucesso            | Taxa mínima de sucesso de 99,99%                                                       |
| Capacidade de processamento| 100 requisições/segundo                                                                |
| Suporte técnico            | Disponível todos os dias, das 9h às 18h, com resposta em até 1 dia útil                |

## Diagrama de Realização de Serviços
![ativo](https://github.com/user-attachments/assets/4dac7141-8036-4a15-b19d-2e79169371ef)
![autenticar-usuario](https://github.com/user-attachments/assets/ce53c3a0-ff85-4633-851c-38b5c7715403)
![carteira](https://github.com/user-attachments/assets/9e81836c-aa76-495c-85c9-da93993fee84)
![cliente](https://github.com/user-attachments/assets/66ebf9c9-ac7f-42c8-82b9-0e90f68cf909)
![llm](https://github.com/user-attachments/assets/79662abd-b7c7-4e42-9ded-b36257e1f1a1)
![neg-ativos](https://github.com/user-attachments/assets/7b0687fd-eacc-46a1-b9aa-93918e749777)
![rec-ia](https://github.com/user-attachments/assets/f7293c96-66ce-4786-a933-a19c406a9ecc)
![ativo](https://github.com/user-attachments/assets/eaf6d780-c63e-4550-bbab-c21f1694d58c)
![autenticar-usuario](https://github.com/user-attachments/assets/f5b4865b-b96b-48b5-afe1-cd627720ac20)
![carteira](https://github.com/user-attachments/assets/cc718ce2-b742-4ce2-813c-a7ca0bbd8705)
![cliente](https://github.com/user-attachments/assets/c55c1b84-0c00-4e27-b0b2-fa0fdc739ca8)
![llm](https://github.com/user-attachments/assets/500502a7-4f03-4dff-babd-c9e33a06c0bc)
![neg-ativos](https://github.com/user-attachments/assets/f8276ae9-1aac-4146-836d-e795f6942193)
![rec-ia](https://github.com/user-attachments/assets/174ccf4d-685a-4baf-8608-a0b14a10cbd3)
![WhatsApp Image 2025-05-14 at 17 58 59](https://github.com/user-attachments/assets/9dc9e72f-fd99-46a8-a16a-5a27df89773d)
![WhatsApp Image 2025-05-14 at 18 01 20](https://github.com/user-attachments/assets/bb1c9df8-20ab-4625-bcb9-43c4ce44a86b)
