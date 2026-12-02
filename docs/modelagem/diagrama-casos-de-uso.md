 
```mermaid
flowchart LR
    R["Responsável por<br/>centro de custo"]
    A["Almoxarife"]
    G["Gestor"]
    S["SAP<br/>Business One"]
 
    subgraph SIS["Molise Connect"]
        direction TB
        U1(["Consultar estoque (RF02)"])
        U2(["Criar C.I (RF04, RF05)"])
        U3(["Acompanhar status da C.I (RF06)"])
        U4(["Conferir e separar C.I (RF06)"])
        U5(["Registrar entrada e saída (RF03)"])
        U6(["Registrar entrega (RF11)"])
        U7(["Dar baixa no SAP automaticamente<br/>ao concluir a C.I (RF07)"])
        U8(["Importar itens do SAP (RF08)"])
        U9(["Ver painel e relatórios (RF09, RF10)"])
    end
 
    R --- U1
    R --- U2
    R --- U3
    A --- U4
    A --- U5
    A --- U6
    G --- U9
    U7 --- S
    U8 --- S
 
    style U7 fill:#E3EEF9,stroke:#2B7AD9,stroke-width:3px, color:#1F1F1F
```
 
*casos de uso · 3 perfis, o SAP e 9 funções*
 
O **Responsável** consulta o estoque primeiro e depois cria a CI e acompanha o pedido. O **Almoxarife** confere e separa as CIs primeiro e depois registra as entradas e saídas; também registra as entregas dos fornecedores. Ao concluir a separação, a baixa é feita no SAP automaticamente. O **Gestor** acompanha o painel e os relatórios. O **SAP** recebe as baixas e fornece a lista de itens. O destaque em azul marca a função central do sistema: separar a CI e dar baixa no SAP. O login (RF01) e os alertas (RF12) valem para todos os perfis e não foram desenhados, para não poluir a figura.