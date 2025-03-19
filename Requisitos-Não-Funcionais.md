| ID   | Categoria       | Requisito Não Funcional            | Descrição |
|------|---------------|-----------------------------------|-----------|
| RNF01 | Segurança     | Autenticação multifator (MFA)    | O sistema deve exigir autenticação multifator para acesso, garantindo maior proteção contra acessos não autorizados. |
| RNF02 | Segurança     | Criptografia de dados            | Todas as transações e dados armazenados devem ser protegidos por criptografia AES-256 e TLS 1.3 para comunicações seguras. |
| RNF03 | Segurança     | Proteção contra ataques cibernéticos | O sistema deve implementar mecanismos de proteção contra ataques DDoS, phishing e SQL Injection. |
| RNF04 | Performance   | Tempo de resposta das transações | O tempo médio de processamento de transações deve ser inferior a 1 segundo. |
| RNF05 | Performance   | Tempo de carregamento da interface | A interface deve carregar em menos de 3 segundos em conexões padrão (50 Mbps). |
| RNF06 | Usabilidade   | Interface intuitiva              | A interface deve ser projetada com base em princípios de UX/UI para facilitar o uso tanto para investidores experientes quanto para iniciantes. |
| RNF07 | Usabilidade   | Acessibilidade                   | O software deve ser compatível com tecnologias assistivas, como leitores de tela, e seguir as diretrizes WCAG 2.1. |
| RNF08 | Disponibilidade | Alta disponibilidade (HA)      | O sistema deve ter uma disponibilidade mínima de 99,9% para garantir operações ininterruptas. |
| RNF09 | Confiabilidade | Backup e recuperação de desastres | O sistema deve realizar backups diários e possuir um plano de recuperação de desastres (RPO ≤ 5 minutos, RTO ≤ 30 minutos). |
| RNF10 | Compatibilidade | Suporte multiplataforma        | O software deve estar disponível como web app (navegadores modernos) e aplicativo mobile (Android e iOS). |
| RNF11 | Regulamentação | Conformidade legal              | O sistema deve estar alinhado com regulamentações do setor financeiro e cripto, como KYC, AML e GDPR. |
| RNF12 | Escalabilidade | Suporte a crescimento de usuários | O sistema deve suportar um aumento de 10x no número de usuários sem degradação perceptível de performance. |
| RNF13 | Monitoramento  | Logs e auditoria                | O sistema deve registrar logs detalhados de atividades para fins de auditoria e monitoramento de segurança. |
| RNF14 | Integração     | APIs para negociações automatizadas | A plataforma deve disponibilizar APIs seguras para integração com bots e ferramentas de trading automatizado. |
| RNF15 | Manutenibilidade | Atualizações contínuas       | O software deve ser projetado para receber atualizações frequentes sem comprometer a disponibilidade. |
