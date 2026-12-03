# 7. Gerência da configuração de software

A Gerência da Configuração de Software (GCS) do **Molise Connect** é realizada por meio do sistema de controle de versão distribuído **Git**, hospedado na plataforma **GitHub**, garantindo rastreabilidade histórica, trabalho paralelo organizado entre os três integrantes e integridade de todos os artefatos produzidos (documentação, modelagem, protótipos e código-fonte).

* **Endereço do repositório oficial:** [https://github.com/devvinir/molise-connect](https://github.com/devvinir/molise-connect)

## 7.1 Organização do repositório

| Pasta ou arquivo | Conteúdo |
| :--- | :--- |
| `README.md` | Apresentação do projeto Molise Connect, contextualização do problema na Molise Ltda., integrantes da equipe, stack tecnológica e guia de navegação. |
| `docs/` | Versões consolidadas deste documento final de Engenharia de Software (`.pdf` e `.docx`) e relatórios de acompanhamento. |
| `docs/requisitos/` | Especificação detalhada de Requisitos Funcionais (RF), Não Funcionais (RNF), Regras de Negócio (RN), Critérios de Aceitação e Product Backlog priorizado (MOSCOW). |
| `docs/modelagem/` | Arquivos editáveis e exportações em imagem dos Diagramas de Casos de Uso, Diagramas de Atividades e Modelagem Relacional do PostgreSQL. |
| `docs/prototipo/` | Capturas das telas de média/alta fidelidade (Dashboard, Estoque, Nova CI, Pendências, Relatórios, Entregas e Alertas) e link de acesso ao projeto no Figma. |
| `docs/testes/` | Plano de Testes e Validação, roteiro de testes de usabilidade com usuários-piloto e planilha de registro/evidências de execução. |
| `src/` | Diretório reservado para o código-fonte da aplicação, subdividido em `src/backend/` (API Java Spring Boot) e `src/frontend/` (aplicação web/mobile Angular). |

## 7.2 Como a equipe trabalha com o Git

* **Estratégia de Branches:**
  * `main`: contém exclusivamente versões estáveis, revisadas e consolidadas dos artefatos e entregas do projeto.
  * **Branches de trabalho:** cada nova tarefa, documento ou funcionalidade é desenvolvida em uma branch isolada criada a partir da `main`, seguindo nomenclatura descritiva por escopo, por exemplo: `docs/requisitos-e-modelagem`, `docs/plano-de-testes`, `feat/api-integracao-sap` e `feat/tela-nova-ci`.

* **Padrão de Commits:**
  Todas as alterações são registradas em commits atômicos e frequentes, utilizando prefixos semânticos (`docs:`, `feat:`, `fix:`, `refactor:`) seguidos de descrição objetiva da modificação (ex.: `docs: adiciona casos de teste CT01 a CT11 e matriz de validação` ou `docs: atualiza diagramas de casos de uso e atividades`).

* **Integração:**
  Nenhuma alteração é enviada diretamente para a `main`. Ao concluir uma tarefa em sua branch, o integrante abre um *Pull Request* no GitHub descrevendo o que foi produzido. Outro membro da equipe realiza a revisão do conteúdo e aprova o *merge* para a branch principal, assegurando dupla verificação e evitando conflitos.

* **Versão:**
  Marcos relevantes do projeto são marcados com tags Git anotadas para permitir recuperação exata de cada entrega acadêmica, tais como `v0.1-prototipo-figma` (conclusão da prototipação e requisitos) e `v1.0-entrega-final` (versão consolidada da documentação de Engenharia de Software).

* **Autoria:**
  Cada integrante realiza commits e revisões autenticado em sua própria conta GitHub vinculada ao repositório (`devvinir` — Vinícius Rodrigues; Ingrid Santos Ferreira; Lucas Carlos Almeida de Souza), permitindo auditar individualmente a autoria, a frequência e o histórico completo de contribuições por meio do comando `git log` e da aba **Insights > Contributors** do GitHub.