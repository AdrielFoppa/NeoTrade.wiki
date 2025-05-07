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


