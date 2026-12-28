# Terminal Financeiro BR

Terminal financeiro pessoal para celular, inspirado no [FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) (inspiração de conceito, sem cópia de código) e adaptado ao mercado brasileiro.

## Telas

1. **Painel do dia** — Ibovespa, IFIX, dólar, euro, Selic, CDI, IPCA e Bitcoin, com fonte e horário da cotação.
2. **Minha carteira** — posições (ações, FIIs, Tesouro Direto, CDB, fundos), preço médio, valor atual, lucro/prejuízo e alocação por classe e corretora.
3. **Watchlist** — ativos acompanhados com alerta de preço.
4. **Proventos** — dividendos e JCP recebidos e a receber, por mês.
5. **Renda fixa** — Tesouro, CDB/LCI/LCA, vencimentos e simulador de juros compostos com IR regressivo.
6. **Notícias e agenda** — mercado brasileiro, agro e agenda econômica (Copom, IPCA).
7. **Análise** — relatório em 6 seções no padrão de analista financeiro, só com dados reais da carteira.

## Princípios

- Português brasileiro, valores em R$, datas dd/mm/aaaa.
- Nenhum dado inventado: cotação, posição ou provento ausente aparece como "sem dado", com fonte e última atualização.
- Dado real, estimativa e simulação sempre rotulados. Simulação não é recomendação de investimento.
- Sem login de corretora: a carteira entra por lançamento manual ou extrato.
- Cotações gratuitas com atraso (~15 min), rotulado na tela.

## Comando de criação

O prompt/comando usado para especificar o terminal está em [COMANDO.md](COMANDO.md).
