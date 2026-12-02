# Etapa 3 — Engenharia de Requisitos

## 3.1 Requisitos Funcionais (RF)
* **RF01 — Autenticação e Controle de Acesso (Must Have):** O sistema deve permitir o login de usuários mediante matrícula ou e-mail e senha, restringindo o acesso às funcionalidades e dados conforme o perfil atribuído (Administrador, Almoxarifado ou Responsável de Obra).
* **RF02 — Consulta de Estoque em Tempo Real (Must Have):** O sistema deve consultar a API *Service Layer* do SAP Business One e exibir a quantidade física disponível de cada EPI atualizado no momento da visualização.
* **RF03 — Criação de Comunicação Interna - C.I. (Must Have):** O sistema deve permitir que o Responsável de Obra crie uma nova C.I. selecionando um de seus Centros de Custo vinculados, adicionando um ou mais EPIs e especificando as quantidades desejadas.
* **RF04 — Seleção Rápida por Kits de EPI (Should Have):** O sistema deve disponibilizar atalhos de "Kits Pré-definidos" (como Admissão, Podador e Roçador) que preencham automaticamente a lista de EPIs padrão na tela de Nova C.I.
* **RF05 — Gestão e Baixa de Separação no Almoxarifado (Must Have):** O sistema deve listar todas as C.I.s criadas com status "Pendente" para o perfil Almoxarifado, permitindo que o operador confirme a separação física e altere o status do pedido para "Entregue".
* **RF06 — Dashboard Gerencial e Alertas (Should Have):** O sistema deve apresentar um painel inicial contendo indicadores visuais com o resumo de C.I.s pendentes, histórico recente de movimentações e alertas automáticos para EPIs com estoque baixo.
* **RF07 — Relatórios e Histórico de Movimentações (Could Have):** O sistema deve permitir a consulta e filtragem do histórico de C.I.s e entregas realizadas por período, tipo de EPI ou Centro de Custo.

## 3.2 Requisitos Não Funcionais (RNF)
* **RNF01 — Acessibilidade e Usabilidade em Campo (Must Have):** A interface deve seguir os padrões WCAG 2.2 (nível AA), apresentando relação de contraste mínima de 4.5:1, fonte base de no mínimo 16px, botões com área de toque ampliada (mínimo de 44x44px para operação com luvas) e rótulos de texto e ícones associados a cores para usuários daltônicos.
* **RNF02 — Segurança e Proteção de Dados / LGPD (Must Have):** Toda a comunicação entre cliente, servidor e API do SAP deve ocorrer sob protocolo criptografado HTTPS; senhas devem ser armazenadas com hash criptográfico no PostgreSQL, e a sessão móvel deve expirar automaticamente (*timeout*) após 15 minutos de inatividade para mitigar riscos de perda ou furto de aparelhos.
* **RNF03 — Portabilidade e Responsividade (Must Have):** A aplicação front-end (Angular) deve ser totalmente responsiva, operando sem perda funcional nos navegadores modernos de desktops Windows (almoxarifado) e dispositivos móveis Android e iOS (canteiros de obra).
* **RNF04 — Disponibilidade e Hospedagem (Should Have):** O sistema deve ser hospedado em instância virtual (VPS) em nuvem com Windows Server, garantindo disponibilidade mínima de 99,9% em horário comercial e rotinas diárias de backup automatizado do banco de dados.

## 3.3 Regras de Negócio (RN)
* **RN01 — Vínculo Exclusivo de Centro de Custo:** Cada Centro de Custo possui apenas um único Responsável autorizado a emitir C.I.s para aquela obra. Contudo, um mesmo usuário responsável pode gerenciar simultaneamente múltiplos Centros de Custo.
* **RN02 — Prevenção de Pedido Sem Saldo:** O sistema não deve permitir a inclusão ou confirmação de um EPI na C.I. caso a quantidade solicitada seja superior ao saldo disponível retornado pelo SAP Business One em tempo real.
* **RN03 — Baixa Manual no ERP na Fase 1:** A confirmação de entrega da C.I. no sistema web/mobile atualiza apenas o controle interno da aplicação; a baixa contábil oficial no SAP continuará sendo realizada manualmente pelo almoxarife após a conferência física.
* **RN04 — Imutabilidade de C.I. Entregue:** Uma vez que uma C.I. tenha seu status alterado para "Entregue" pelo almoxarifado, seus itens e quantidades não poderão mais ser editados ou excluídos, garantindo a integridade da auditoria.

## 3.4 Critérios de Aceitação (Principais Funcionalidades)

### Funcionalidade: Criação de Nova C.I. com Validação de Estoque (RF03 / RN02)
* **Cenário 1 — Pedido dentro do estoque disponível:**
  * **Dado que** o responsável de obra está autenticado e acessa a tela "Nova C.I.",
  * **Quando** ele seleciona um centro de custo vinculado ao seu perfil, escolhe um EPI com saldo de 20 unidades no SAP e informa a quantidade "5",
  * **Então** o sistema permite adicionar o item, registra a C.I. com status "Pendente" e a exibe imediatamente na fila do almoxarifado.
* **Cenário 2 — Tentativa de pedido acima do estoque (Prevenção de Erro):**
  * **Dado que** um EPI possui saldo de 2 unidades exibido na tela,
  * **Quando** o responsável tenta solicitar 3 unidades desse item,
  * **Então** o sistema bloqueia a ação, destaca o campo e exibe a mensagem clara: "Quantidade solicitada indisponível no estoque atual".

### Funcionalidade: Separação e Entrega de EPIs no Almoxarifado (RF05 / RN04)
* **Cenário 1 — Confirmação de entrega física:**
  * **Dado que** o operador do Almoxarifado abre uma C.I. com status "Pendente" na Tela de Separação,
  * **Quando** ele confere os itens listados e clica no botão "Confirmar Entrega",
  * **Então** o sistema registra a data/hora e o usuário responsável pela entrega, altera o status da C.I. para "Entregue" e bloqueia qualquer alteração futura neste registro.

### Funcionalidade: Controle de Sessão em Dispositivos Móveis (RNF02)
* **Cenário 1 — Expiração por inatividade (Contexto BYOD):**
  * **Dado que** um encarregado acessou o sistema pelo smartphone no canteiro de obras,
  * **Quando** o aparelho permanecer sem interação no sistema por 15 minutos consecutivos,
  * **Então** o sistema encerra a sessão automaticamente e redireciona a tela para o formulário de login, exigindo nova autenticação.
  