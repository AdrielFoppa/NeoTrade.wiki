## 2 Análise de Serviços

### 2.1 Identificação de Operações Candidatas

| Operação Candidata                     | Modelo To Be | Casos de Uso |
|----------------------------------------|--------------|--------------|
| Conferir dados                         | X            |              |
| Cadastrar cliente                      | X            | X            |
| Criar nova carteira                    | X            |              |
| Autenticar usuário (multifator)        | X            | X            |
| Visualizar ativos                      | X            | X            |
| Visualizar ativos disponíveis          | X            | X            |
| Vender ativos                          | X            | X            |
| Comprar ativos                         | X            | X            |
| Recomendar com IA                      | X            | X            |
| Realizar conversa com LLM especializada| X            | X            |
| Recuperar ativos da carteira           |              | X            |
| Recuperar ativos disponíveis para compra|              | X            |
| Analisar mercado com IA                |              | X            |
| Verificar saldo                        |              | X            |
| Verificar cotação atual                |              | X            |
| Atualizar saldo                        |              | X            |
| Enviar notificação de sistema fora do ar|              | X            |
---

### 2.2 Serviços Candidatos Identificados

**<<Serviço Ativo>>**  
- Visualizar ativos  
- Visualizar ativos disponíveis  
- Vender ativos  
- Comprar ativos  
- Recuperar ativos disponíveis para compra  
- Recuperar ativos da carteira  

**<<Serviço LLM>>**  
- Realizar conversa com LLM especializado  

**<<Serviço Recomendar com IA>>**  
- Analisar mercado com IA  
- Recomendar com IA  

**<<Serviço Enviar Notificações>>**  
- Enviar informação de sistema fora do ar  

**<<Serviço Cliente>>**  
- Conferir dados  
- Cadastrar cliente  
- Criar nova carteira  
- Autenticar usuário (multifator)  
- Verificar saldo  
- Atualizar saldo  

![Descrição da imagem](caminho/para/imagem2.png)  
*Legenda da imagem, se necessário.*

---

### 2.3 Camada de Serviços  
**Tarefa:** Serviço Recomendar com IA  
**Entidade:** Serviço Cliente, Serviço Ativo, Serviço LLM  
**Utilitário:** Serviço Enviar Notificações  

![Descrição da imagem](caminho/para/imagem3.png)  
*Legenda da imagem, se necessário.*

---

### 2.4 Análise de Gaps  

| Serviço candidato          | Operação candidata                     | Cenário de reuso                                                                 |
|----------------------------|----------------------------------------|----------------------------------------------------------------------------------|
| Cliente                    | Conferir dados                         | Não existe                                                                       |
| Cliente                    | Cadastrar cliente                      | Não existe                                                                       |
| Cliente                    | Criar nova carteira                    | Não existe                                                                       |
| Cliente                    | Autenticar usuário (multifator)        | Existe, serviço de provedores OAuth (e.g. Google)                                |
| Ativo                      | Visualizar ativos                      | Não existe                                                                       |
| Ativo                      | Visualizar ativos disponíveis          | Existe parcialmente, APIs de cripto, sendo necessário implementar uma integração |
| Ativo                      | Vender ativos                          | Existe parcialmente, APIs de cripto, sendo necessário implementar uma integração |
| Ativo                      | Comprar ativos                         | Existe parcialmente, APIs de cripto, sendo necessário implementar uma integração |
| Recomendar com IA          | Recomendar com IA                      | Não existe                                                                       |
| LLM                        | Realizar conversa com LLM especializada| Existe, API de LLM (e.g. OpenAI)                                                |
| Ativo                      | Recuperar ativos da carteira           | Não existe                                                                       |
| Ativo                      | Recuperar ativos disponíveis para compra| Existe parcialmente, APIs de cripto, sendo necessário implementar uma integração |
| Recomendar com IA          | Analisar mercado com IA                | Não existe                                                                       |
| Cliente                    | Verificar saldo                        | Não existe                                                                       |
| Ativo                      | Verificar cotação atual                | Existe parcialmente, APIs de cripto, sendo necessário implementar uma integração |
| Cliente                    | Atualizar saldo                        | Não existe                                                                       |
| Enviar notificações        | Enviar notificação de sistema fora do ar| Não existe                                                                       |

![Descrição da imagem](caminho/para/imagem4.png)  
*Legenda da imagem, se necessário.*