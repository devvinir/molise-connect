 
```mermaid
flowchart TD
    subgraph RESP["Responsável"]
        A1["Cria a C.I com os<br/>itens do pedido"]
    end
    subgraph ALMOX["Almoxarife"]
        A3["Abre a C.I e separa<br/>os itens (Separando)"]
        A4["Conclui a separação<br/>da C.I"]
        A6["Baixa fica pendente e<br/>é reenviada (RNF04)"]
    end
    subgraph SIS["Sistema e SAP"]
        D1{"Campos<br/>completos?"}
        A2["Coloca a C.I na fila<br/>com status Pendente"]
        A5["Envia a baixa ao SAP<br/>por API (RF07)"]
        D2{"SAP<br/>confirmou?"}
        A7["C.I vira Lançada e o<br/>estoque é atualizado"]
    end
 
    A1 --> D1
    D1 -- não --> A1
    D1 -- sim --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> D2
    D2 -- não --> A6
    A6 --> A5
    D2 -- "sim (RN05)" --> A7
 
    style D2 fill:#E3EEF9,stroke:#2B7AD9,stroke-width:3px, color:#1F1F1F
```
 
*fluxo da CI · 3 raias e 2 decisões*
 
O fluxo mostra as regras mais importantes. Uma CI incompleta volta para o responsável (RN01). A CI só passa a Lançada depois que o SAP confirma a baixa (RN05). Se o envio ao SAP falhar, a baixa fica pendente e é reenviada, sem perder dados (RNF04).