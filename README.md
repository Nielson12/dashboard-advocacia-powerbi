# Dashboard Power BI — Escritório de Advocacia

Projeto de portfólio em Power BI com 5 páginas para análise de processos, financeiro, clientes, prazos, atendimentos e indicadores gerenciais de um escritório de advocacia.

![Visão Geral dos Processos](imagens/pagina-1.png)

## Páginas

1. **Visão Geral dos Processos** — total de processos, valor pago, saldo em aberto, % de prazos atrasados, processos por departamento, situação, advogado e tipo.
2. **Financeiro e Clientes** — situação financeira das parcelas, valor recebido por departamento, principais clientes, processos por cidade/estado e prazos por situação.
3. **Prazos e Evolução** — evolução mensal de aberturas, resultados dos processos, processos abertos por ano e prazos atrasados por departamento.
4. **Atendimentos e Recebimentos** — valor recebido por ano, processos por tipo de cliente, atendimentos por departamento e por tipo.
5. **Indicadores Gerenciais** — evolução mensal de atendimentos, horas de atendimento, valor médio das causas, saldo em aberto e parcelas atrasadas por departamento.

## Destaques da base analisada

- 2.500 processos
- R$ 8.971.718,75 em valor pago
- R$ 9.352.918,75 de saldo em aberto
- 60,19% de prazos atrasados
- 7.500 atendimentos

## Modelagem de dados

O modelo usa tabelas fato e dimensão relacionadas: F_Processos, F_Financeiro, F_Prazos e F_Atendimentos ligadas às dimensões D_Processos, D_Clientes, D_Advogados, D_Departamentos e D_Calendario, com medidas em DAX.

![Modelo de relacionamentos](imagens/modelo.png)

## Recursos do painel

- Navegação por botões entre as páginas
- Botão Limpar Filtros
- Filtros por ano e departamento
- Identidade visual escura com turquesa e dourado

## Ferramenta

- Power BI Desktop

## Arquivo do projeto

O arquivo `Portifolio-Advogados.pbix` contém o relatório completo. O vídeo `portfolio-navegacao.mp4` mostra a navegação pelas páginas e o modelo de relacionamentos.
