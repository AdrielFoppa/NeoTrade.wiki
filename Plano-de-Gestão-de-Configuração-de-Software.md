## 1. Itens de Configuração (ICs)

### Tabela de Itens de Configuração

| Nome do IC                              | Motivo da Inclusão                                                       | Responsável |
|-----------------------------------------|--------------------------------------------------------------------------|-------------|
| Canvas                                  | Define o escopo inicial e os principais objetivos do projeto.             | PO     |
| Documento de Requisitos Não Funcionais  | Especifica claramente as funções e restrições do sistema.                | PO          |
| Relatório de Análise de Riscos           | Mapeia e avalia os riscos que podem afetar o projeto.                    | PO     |
| Diagrama de Casos de Uso                 | Representa visualmente os fluxos de interação, arquitetura e estrutura do sistema. | DEV         |
| Documento de Regras de Negócio           | Estabelece diretrizes específicas para cada contexto de negócio.         | PO     |
| Modelo To Be                             | Descreve o estado final ideal do sistema após a implementação.           | PO     |
| Plano de Gerenciamento de Configuração  | Define os processos de controle e versionamento dos ICs.                 | PO     |
| Cronograma de Entregas                  | Planeja e acompanha os prazos e marcos do projeto.                       | SCRUM MASTER     |
| Código-fonte (Frontend e Backend)       | Realiza a implementação das funcionalidades descritas nos requisitos.    | DEV         |
| Scripts para Banco de Dados             | Automatizam a criação e atualização do banco de dados.                   | DEV         |
| Configurações de Ambiente               | Padronizam os ambientes de desenvolvimento, testes e produção.           | DEV         |
| Planos de Testes e Relatórios de Resultados | Validam o funcionamento das funcionalidades desenvolvidas.             | DEV         |
| Arquivos de Log                         | Registram eventos e erros durante a execução do sistema.                 | DEV         |

---

## 2. Diretrizes para Identificação dos ICs

- Cada IC deve conter:
  - Um nome claro e único
  - Identificação do autor
  - Propósito do item
  - Histórico de alterações (com versão e descrição)
  - Responsável pela última revisão

### Padrão de Nomenclatura

- **Documentos**: `DOC_<Categoria>_<Descrição>_v<versão>.<extensão>`
- **Códigos**: `SRC_<Módulo>_<Função>_v<versão>.<extensão>`
- **Scripts**: `SCRIPT_<Finalidade>_v<versão>.<extensão>`
- **Diagramas**: `DIAG_<Tipo>_<Descrição>_v<versão>.<extensão>`

### Exemplos

- `DOC_RequisitosFuncionais_v1.0.pdf`
- `SRC_Backend_Autenticacao_v1.2.py`
- `DIAG_CasoDeUso_Consulta_v1.0.png`

---

## 3. Estrutura para Organização dos ICs no Repositório

- **Wiki**: Repositório de toda a documentação do projeto.
- **/src**: Diretório contendo o código-fonte organizado por camadas ou módulos.
- **/scripts**: Scripts auxiliares para automação de tarefas.
- **/diagrams**: Armazenamento de diagramas UML.
- **/docs**: Armazenamento documentos relacionados à gestão/engenharia do projeto.
- **/config**: Arquivos de configuração de ambiente.
- **/testes**: Planos de testes e evidências de execução.
- **/logs**: Arquivos de registros de execução.

---

## 4. Normas para Controle de Alterações e Versionamento dos ICs

### 4.1 Controle de Alterações

- Cada modificação deve ser documentada com:
  - Detalhamento da alteração
  - Nome do autor
  - Data da modificação
  - Avaliação do impacto
- Alterações na linha de base necessitam de aprovação formal.

### 4.2 Gerenciamento de Versões

- O controle de versões será realizado com Git.
- Adotaremos o padrão de versionamento SemVer: `MAJOR.MINOR.PATCH`
  - **MAJOR**: Mudanças incompatíveis com versões anteriores.
  - **MINOR**: Inclusão de funcionalidades compatíveis.
  - **PATCH**: Correções e ajustes menores.

### 4.3 Estratégia de Branches

- `main`: Código estável e pronto para produção.
- `develop`: Linha de desenvolvimento contínuo.
- `feature/<nome>`: Desenvolvimento de novas funcionalidades.
- `hotfix/<nome>`: Correções urgentes diretamente em produção.

### 4.4 Padrão de Commits

- Mensagens de commit devem seguir o formato:
  - `[tipo]: descrição`

#### Exemplos

- `feat: visualizacao de ativos`
- `fix: corrigir bug na analise de ia`
- `docs: atualizar diagrama de casos de uso`
- `refactor: otimizar performance das operacoes de compra e venda`

### 4.5 Auditorias de GCS

- Auditorias regulares serão conduzidas para:
  - Confirmar se todos os ICs estão devidamente registrados no repositório.
  - Garantir a integridade das linhas de base.
  - Validar a consistência entre documentação e entregas do projeto.
