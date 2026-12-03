# 6. Plano de testes e validação

O presente Plano de Testes e Validação estabelece como a equipe verificará se o **Molise Connect** foi construído em conformidade com os requisitos especificados e se atende às necessidades operacionais reais do almoxarifado e dos encarregados de obra da **Molise Serviços e Construções Ltda.**, seguindo a taxonomia proposta por Ian Sommerville (*Engenharia de Software*).

## 6.1 Objetivos dos testes

* **Verificação técnica:** assegurar que todas as funcionalidades (RF), regras de negócio (RN) e requisitos não funcionais (RNF) operam conforme especificado na Seção 3.
* **Validação com o usuário final:** comprovar que a solução elimina o uso de papel e WhatsApp nas solicitações de EPIs, reduz o retrabalho no almoxarifado e resolve a divergência entre o estoque físico e o SAP Business One.
* **Detecção precoce de falhas:** identificar erros de lógica, usabilidade ou integração ainda durante as sprints de desenvolvimento, reduzindo o custo de correção.
* **Garantia de confiabilidade na integração:** assegurar que a leitura de saldos e o envio de baixas para a API *Service Layer* do SAP Business One ocorram de forma íntegra e resiliente a falhas de rede.

## 6.2 Escopo

* **Serão verificados:**
  * **Todos os requisitos funcionais prioritários (Must Have e Should Have):** autenticação e controle de acesso por perfil (RF01, RF02), movimentação e consulta de estoque em tempo real via SAP (RF03, RF04), criação de Comunicação Interna (CI) com atalhos de kits pré-definidos (RF05, RF06), fila única e separação no almoxarifado com baixa automática (RF07), dashboard gerencial (RF08), alertas críticos de estoque (RF09) e emissão de relatórios filtrados (RF10).
  * **Todas as regras de negócio mapeadas (RN01 a RN04):** incluindo o bloqueio de pedidos acima do saldo disponível no SAP e a imutabilidade de CIs concluídas.
  * **Requisitos não funcionais críticos (RNF01 a RNF04):** acessibilidade WCAG 2.2 AA para uso em canteiros de obra (botões $\ge 44 \times 44\text{ px}$ para uso com luvas, contraste $\ge 4,5:1$ e fonte $\ge 16\text{ px}$), segurança via HTTPS e expiração de sessão móvel por inatividade (política BYOD), responsividade multiplataforma (Windows, Android/iOS) e disponibilidade da VPS Windows Server.
* **Fora do escopo desta fase:** testes de estresse com volume massivo acima de 1.000 itens simultâneos e testes avançados de intrusão (*pentest*), previstos para ciclos futuros de evolução.

## 6.3 Tipos de testes e justificativas

Os tipos seguem a divisão apresentada por Sommerville.

| Tipo | O que verifica | Por que usar | Quando |
| :--- | :--- | :--- | :--- |
| **Testes de desenvolvimento** | Unidades isoladas de código (classes e métodos do back-end Java/Spring Boot e componentes Angular), como validação de saldo antes do envio da CI (RN02) e cálculo de estoque mínimo/crítico. | Permite detectar falhas de lógica imediatamente após a codificação, momento em que a correção possui o menor custo e impacto no cronograma enxuto de 8h semanais da equipe. | Contínuo, ao longo das Sprints 2, 3 e 4, pelos próprios desenvolvedores. |
| **Testes de sistema** | O funcionamento integrado entre o front-end Angular, a API REST Java, o banco PostgreSQL e a API *Service Layer* do SAP Business One em ambiente de homologação. | A integração em tempo real com o SAP é o principal risco técnico do projeto; testar o sistema completo garante que os módulos interajam sem perda de dados ou falhas de comunicação. | Ao final das Sprints 3 e 4. |
| **Testes de release** | A versão candidata à entrega implantada na VPS Windows Server, verificando todos os critérios de aceitação (Seção 3.4) e requisitos não funcionais (acessibilidade, responsividade e HTTPS). | Confirma que a aplicação está estável, segura e compatível com o ambiente corporativo da Molise antes da liberação para os colaboradores. | Sprint 5. |
| **Testes de usuário (alfa, beta e aceitação)** | A adequação da interface e do fluxo às necessidades reais de pessoas com pouca familiaridade tecnológica (encarregados de obra e almoxarife). | Como o sucesso do projeto depende da adesão de colaboradores acostumados ao papel e ao WhatsApp, a validação prática garante que a interface seja intuitiva e funcional em campo. | **Alfa:** equipe (Ingrid, Lucas e Vinícius);<br>**Beta:** usuários-piloto na Molise;<br>**Aceitação:** gestor/TI da Molise (Sprint 5). |

## 6.4 Casos de teste

| ID | Requisito | Procedimento | Resultado esperado |
| :--- | :--- | :--- | :--- |
| **CT01** | RF01, RNF03 | Entrar como Responsável e tentar abrir a tela de separação. Depois, entrar como Almoxarife e abrir a mesma tela. | Para o Responsável, o acesso é negado com uma mensagem clara. Para o Almoxarife, a tela abre. |
| **CT02** | RF02, RNF02 | Digitar parte do nome de um item existente e filtrar por categoria. Repetir com um item que não existe. | O item aparece com quantidade, mínimo e situação em até 3 segundos. Para o item inexistente, aparece a mensagem de que nada foi encontrado. |
| **CT03** | RF03, RN03 | Em um item com 10 unidades, registrar entrada de 5. Depois tentar registrar saída de 20. | Após a entrada, o saldo é 15 e aparece no histórico. A saída de 20 é bloqueada com aviso de saldo insuficiente. |
| **CT04** | RF04, RN01 | Tentar enviar uma CI sem centro de custo. Depois preencher tudo e enviar. | O envio incompleto é bloqueado e o campo que falta é indicado. A CI completa aparece na fila do almoxarifado. |
| **CT05** | RF05, RN06 | Escolher o Kit Podador, remover um item, alterar uma quantidade e adicionar um item avulso. | A CI reflete todas as alterações feitas sobre o kit. |
| **CT06** | RF06 | Abrir a fila e mudar o status de uma CI de Pendente para Separando e depois para Separada. | A fila mostra o status atualizado e o responsável consegue ver o novo status do pedido. |
| **CT07** | RF07, RN05 | No ambiente de testes do SAP, concluir a separação de uma CI. | A baixa é enviada, o SAP confirma, a CI vira Lançada e o estoque diminui. O mesmo movimento aparece no SAP. |
| **CT08** | RNF04 | Interromper a conexão com o SAP e concluir uma separação. Depois restabelecer a conexão. | A baixa fica como pendente de envio e, ao voltar a conexão, é enviada uma única vez, sem duplicar. |
| **CT09** | RF09, RN04 | Cadastrar três itens: mínimo 20 com 8 unidades, mínimo 20 com 15 unidades e um item sem saída há 35 dias. Abrir o painel. | O primeiro aparece como crítico, o segundo como baixo e o terceiro como parado. |
| **CT10** | RNF01 | Navegar pelas telas principais usando apenas o teclado e conferir contraste e tamanho do texto com uma ferramenta de acessibilidade. | Todas as ações podem ser feitas pelo teclado, o contraste é de pelo menos 4,5:1 e o texto tem pelo menos 16 px. |
| **CT11** | RF10 | Gerar o relatório de CIs separadas filtrando por um período e um centro de custo. | A lista traz só as CIs do período e do centro escolhidos e o total confere com o histórico. |

## 6.5 Estratégia de validação com foco nas necessidades dos usuários

Para validar se o Molise Connect resolve efetivamente os gargalos observados na imersão (sonda cultural, etnografia e mapas de empatia), a equipe conduzirá sessões práticas diretamente com os usuários reais da Molise:

* **Quem participa:** o almoxarife responsável pela separação (perfil Almoxarifado), 2 a 3 encarregados de frente de obra (perfil Responsável, incluindo equipes de poda/zeladoria) e 1 representante da gestão/TI da Molise.
* **Como:** cada participante receberá um roteiro objetivo de tarefas reais: (i) consultar disponibilidade de um EPI no celular, (ii) emitir uma CI utilizando o atalho de Kit, (iii) separar a CI na fila do almoxarifado e (iv) verificar o histórico. A equipe observará a execução sem intervir, registrando hesitações, tempo de conclusão e dúvidas espontâneas.
* **Depois da sessão:** ao término das tarefas, os usuários responderão a um questionário rápido (escala Likert de 1 a 5) avaliando clareza dos ícones/textos, tamanho dos botões em tela móvel, facilidade de uso sem auxílio e confiança no saldo exibido.
* **Comparação antes e depois:** O sistema será aceito quando atingir estas metas:

### Indicadores de aceitação da solução

* **Eficácia operacional:** mínimo de 80% dos usuários-piloto concluindo a criação e separação de uma CI sem ajuda técnica.
* **Confiabilidade de estoque:** divergência máxima de 2% entre o saldo exibido no Molise Connect, o SAP Business One e a contagem física em uma amostra de 50 EPIs.
* **Desempenho e acessibilidade:** tempo de resposta de até 3 segundos nas consultas e aprovação em 100% dos critérios críticos (CT01 a CT11).

| Dimensão | Critério de qualidade | Evidência | Meta de aceitação |
| :--- | :--- | :--- | :--- |
| **Funcionalidade** | Criar CI com kits, separar, dar baixa e registrar entradas e saídas funcionam | Casos de teste CT01 a CT11 | 100% dos casos críticos aprovados |
| **Integração e confiabilidade** | A baixa feita no sistema aparece no SAP e o estoque bate com o físico | Comparação entre sistema, SAP e contagem física | Divergência de no máximo 2% em uma amostra de 50 itens |
| **Desempenho** | Consulta de estoque e painel respondem rápido | Tempo de resposta medido | Até 3 segundos nas telas principais |
| **Usabilidade e acessibilidade** | Pessoas com pouca familiaridade criam uma CI sozinhas | Teste com usuários-piloto | Pelo menos 80% concluem a tarefa sem ajuda |
| **Segurança e privacidade** | Acesso por perfil e comunicação protegida | Checklist de segurança | 100% das telas restritas por perfil e tráfego via HTTPS |

## 6.6 Registro e tratamento dos resultados

* **Planilha de Execução de Testes:** cada caso executado será documentado em planilha padronizada (`docs/testes/registro-testes.xlsx`) contendo: ID do caso de teste, data/hora, integrante executor, ambiente (homologação/piloto), status (Passou ou Falhou), evidência (captura de tela ou log da API) e observações.
* **Rastreamento e classificação de defeitos:** toda falha encontrada será convertida em uma *Issue* no repositório GitHub do projeto, classificada por severidade:
  * **Alta (Crítica):** bloqueia o fluxo principal, gera inconsistência com o SAP ou expõe dados (correção obrigatória imediata na mesma sprint).
  * **Média:** prejudica a experiência, mas possui contorno operacional (priorizada para a sprint corrente ou subsequente).
  * **Baixa:** ajustes estéticos, ortográficos ou de alinhamento visual (tratada conforme disponibilidade do backlog).
* **Teste de regressão e fechamento:** após o desenvolvedor corrigir a falha e integrar o ajuste via *Pull Request*, o responsável por QA (Lucas Carlos) reexecuta o caso de teste original; a *Issue* só é encerrada mediante comprovação de sucesso e apresentação dos indicadores na reunião de revisão com a Molise.