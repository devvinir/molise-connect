# Etapa 1 — Compreensão do Problema e Viabilidade

## 1.1 Descrição e Contextualização do Problema
A **Molise Serviços e Construções Ltda.** atua na prestação de serviços de zeladoria urbana, pavimentação, drenagem, contenção de encostas, redes subterrâneas e edificações. Operacionalmente, suas obras são organizadas por **Centros de Custo** (ex.: manejo arbóreo), e cada frente de trabalho demanda **Equipamentos de Proteção Individual (EPIs)** e insumos de manutenção.

Atualmente, o processo de solicitação e controle desses itens é inteiramente manual e fragmentado:
* Os responsáveis pelas obras solicitam EPIs por meio de anotações em papel, impressões ou mensagens informais via WhatsApp.
* O controle do almoxarifado é realizado em múltiplas planilhas distintas e contagens físicas semanais.
* **Problema Central:** O estoque físico frequentemente diverge do sistema oficial da empresa (**SAP Business One**). Isso gera retrabalho, sobrecarga cognitiva para a equipe, falta de transparência entre setores, ausência de histórico e relatórios confiáveis, além de atrasos na entrega de equipamentos essenciais à segurança dos trabalhadores.

## 1.2 Identificação dos Principais Interessados (Stakeholders)
* **Encarregados / Responsáveis de Obra (Solicitantes):** Atuam nos canteiros de obra (Centros de Custo) e utilizam o sistema para consultar saldos e emitir Comunicações Internas (C.I.s) solicitando EPIs.
* **Equipe do Almoxarifado (Separadores/Aprovadores):** Recebem as C.I.s na sede, realizam a separação física dos materiais, confirmam a entrega no sistema e efetuam a baixa no SAP.
* **Colaboradores Operacionais (Beneficiários Finais):** Não operam o sistema diretamente, mas são os destinatários finais dos EPIs que garantem sua integridade física no trabalho.
* **Gestão e TI da Molise (Patrocinadores/Suporte):** Utilizam os relatórios e dashboards para tomada de decisão e fornecem o suporte de infraestrutura e acesso às APIs do SAP.
* **Equipe de Desenvolvimento / Squad (Ingrid Santos Ferreira, Vinícius Rodrigues e Lucas Carlos):** Estudantes responsáveis pelo levantamento, design, prototipação, desenvolvimento, testes e implantação da solução.

## 1.3 Objetivos da Solução Proposta
* **Objetivo Geral:** Desenvolver uma aplicação web e mobile responsiva (*Molise Connect*) para digitalizar, centralizar e otimizar o fluxo de Comunicação Interna (C.I.) de solicitação e controle de EPIs, integrando-se em tempo real ao estoque do SAP Business One.
* **Objetivos Específicos:**
  * Eliminar o uso de papel, planilhas paralelas e pedidos informais via WhatsApp.
  * Prevenir erros de solicitação exibindo o saldo real do estoque antes da confirmação do pedido.
  * Fornecer dashboards gerenciais e histórico rastreável de entradas, saídas e pendências por Centro de Custo.
  * Promover a inclusão digital por meio de uma interface simples, acessível e adaptada ao uso em canteiros de obra.

## 1.4 Análise Simplificada de Viabilidade
* **Viabilidade Técnica:** Alta. A solução utiliza tecnologias consolidadas de mercado: **Angular (TypeScript)** no front-end, **Java (Spring Boot)** no back-end e **PostgreSQL** como banco de dados relacional. A integração com o ERP da empresa é viabilizada de forma nativa e segura via requisições HTTPS na API oficial **Service Layer do SAP Business One**.
* **Viabilidade Econômica:** Alta. O custo de implantação é enxuto. Adota-se a política **BYOD (*Bring Your Own Device*)**, aproveitando os computadores já existentes no almoxarifado e os smartphones corporativos ou pessoais dos encarregados. O uso de ferramentas e frameworks *open-source* zera gastos com licenciamento de desenvolvimento, restando apenas o custo previsível de hospedagem em nuvem (VPS Windows Server, estimado em torno de R$ 70,00/mês) e domínio anual (R$ 40,00/ano).
* **Viabilidade Operacional:** Alta. A hospedagem em Windows Server mantém compatibilidade direta com o ecossistema corporativo atual da Molise, facilitando a manutenção pela TI local. Para os usuários finais, a interface foi projetada com foco em usabilidade, botões ampliados (considerando o uso com luvas) e atalhos de "Kits prontos", reduzindo a resistência à mudança.
* **Viabilidade Temporal:** Alta. Conforme detalhado na Estrutura Analítica do Projeto (EAP), o desenvolvimento completo exige **416 horas práticas**, distribuídas em **52 semanas** (ritmo de 8 horas semanais da equipe), encaixando-se perfeitamente no cronograma letivo até o 6º semestre do curso.