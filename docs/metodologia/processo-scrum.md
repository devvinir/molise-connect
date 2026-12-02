# Etapa 2 — Processo e Metodologia de Desenvolvimento

## 2.1 Abordagem Escolhida e Justificativa
Para o desenvolvimento do **Molise Connect**, adotamos uma abordagem **Iterativa e Incremental baseada no framework ágil Scrum**, combinada na fase inicial com a **Prototipação Descartável**.

* **Justificativa:** Optamos por essa abordagem pois modelos sequenciais (como o Cascata) seriam arriscados neste contexto, tendo em vista que colaboradores operacionais da Molise possuem baixa familiaridade tecnológica e precisam validar visualmente os protótipos de tela no Figma antes da programação pela Squad. O uso do **Scrum** permite entregas contínuas de valor (incrementos funcionais), adaptação rápida aos feedbacks da empresa parceira e melhor gestão do tempo reduzido da equipe (8 horas semanais divididas em 2 encontros de 4 horas). A prototipação descartável no Figma precedeu o código para validar fluxos críticos e regras de negócio a baixo custo.

## 2.2 Product Backlog e Priorização (Técnica MoSCoW)

| ID | Funcionalidade / História de Usuário | Prioridade |
| :--- | :--- | :--- |
| **PB01** | Autenticação de usuários e controle de acesso por perfil (Almoxarifado, Responsável de Obra, Admin) e Centro de Custo. | **Must Have** (Essencial) |
| **PB02** | Consulta em tempo real do saldo de EPIs integrado ao SAP Business One (Service Layer). | **Must Have** (Essencial) |
| **PB03** | Emissão de Nova Comunicação Interna (C.I.) vinculada ao Centro de Custo com validação de estoque disponível. | **Must Have** (Essencial) |
| **PB04** | Tela de Separação e Baixa Física para o almoxarifado confirmar a entrega das C.I.s pendentes. | **Must Have** (Essencial) |
| **PB05** | Dashboard principal com fila de pendências, alertas de estoque baixo e resumo de movimentações. | **Should Have** (Importante) |
| **PB06** | Seleção rápida de "Kits de EPIs" pré-configurados por função/obra (ex.: Kit Admissão, Podador, Roçador). | **Should Have** (Importante) |
| **PB07** | Histórico rastreável e emissão de relatórios filtrados por período, EPI ou Centro de Custo. | **Could Have** (Desejável) |
| **PB08** | Baixa automática contábil diretamente no SAP (GoodsIssue) e modo offline para canteiros sem internet. | **Won't Have** (Fase 2) |

## 2.3 Organização das Atividades em Sprints
Alinhado à Estrutura Analítica do Projeto (EAP — 52 semanas / 416 horas totais), o ciclo de desenvolvimento divide-se nas seguintes macro-sprints:

* **Sprint 0 — Descoberta e Prototipação (10,5 semanas / Semestres 1 e 2):** Imersão na Molise, BMC, modelagem conceitual do banco, tabela tecnológica e validação dos protótipos no Figma.
* **Sprint 1 — Infraestrutura e Base de Dados (6,5 semanas / Semestre 3):** Configuração de repositórios Git, criação das tabelas no PostgreSQL e setup inicial dos projetos Angular e Spring Boot.
* **Sprint 2 — Core Back-End e Mock SAP (7 semanas / Semestres 3 e 4):** Desenvolvimento da API REST (autenticação, CRUD de C.I.s) e criação de dados simulados (*Mock*) para testes iniciais.
* **Sprint 3 — Integração Real com SAP (4 semanas / Semestre 4):** Conexão HTTPS com o *Service Layer* do SAP Business One para leitura dinâmica de saldos.
* **Sprint 4 — Desenvolvimento Front-End e Acessibilidade (12,5 semanas / Semestres 4 e 5):** Codificação do Dashboard, tela de Nova C.I. (com Kits), tela de Separação, aplicação de regras WCAG e integração com a API Java.
* **Sprint 5 — Homologação, Deploy e Entrega (11,5 semanas / Semestres 5 e 6):** Testes de usabilidade em campo, configuração do VPS Windows Server, implantação em produção, treinamento da equipe Molise e documentação final.

## 2.4 Distribuição de Responsabilidades (Squad)
* **Vinícius Rodrigues (Líder Técnico, Back-End e Integração):** Responsável pela arquitetura da API em Java (Spring Boot), regras de negócio, integração HTTPS com o SAP Business One e apoio na configuração do servidor VPS.
* **Ingrid Santos Ferreira (UX/UI Design e Front-End):** Responsável pela prototipação no Figma, desenvolvimento das interfaces responsivas em Angular (TypeScript), implementação das diretrizes de acessibilidade e apoio na documentação.
* **Lucas Carlos (Banco de Dados, QA e Documentação):** Responsável pela modelagem e administração do PostgreSQL, planejamento e execução dos testes de qualidade/usabilidade e consolidação da documentação técnica e manuais.