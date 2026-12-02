As telas foram desenhadas no Figma e estão anexadas a este documento (link: [protótipo](https://www.figma.com/proto/FeIag7aYDwep5yagog03Z0/Prototipo-Molise?node-id=43-28&p=f&t=jR1oI2KAvtSOyiLw-1&scaling=scale-down-width&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A11)). A tabela mostra qual requisito cada tela ilustra, para que protótipo, requisitos e testes contem a mesma história.
 
| Tela do protótipo | O que mostra                                                                              | Requisitos | Testes                   |
|-------------------|-------------------------------------------------------------------------------------------|------------|--------------------------|
| Dashboard (Home)  | Itens críticos e parados, estoque por categoria, últimas entradas e saídas, CIs pendentes | RF09       | CT09                     |
| Estoque           | Busca e filtros por categoria, nível e nome; registro de entradas e saídas                | RF02, RF03 | CT02, CT03               |
| Nova CI           | Campos obrigatórios, pedidos prontos (kits) e estoque de cada item                        | RF04, RF05 | CT04, CT05               |
| Pendências        | Fila única de CIs com status                                                              | RF06       | CT06                     |
| Relatórios        | Tipos de relatório e filtros por período, item e centro de custo                          | RF10       | CT11                     |
| Entregas          | Cadastro e exclusão de entregas com nota fiscal                                           | RF11       | Teste básico na sprint 5 |
| Alertas           | Itens críticos e CIs paradas                                                              | RF12       | Teste básico na sprint 5 |