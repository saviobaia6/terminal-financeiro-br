# Comando — Terminal Financeiro BR (inspirado no FinceptTerminal)

Use este comando para criar ou evoluir o terminal:

> Crie um terminal financeiro pessoal para celular (mobile-first, abre no navegador/PWA), inspirado no FinceptTerminal (código aberto, AGPL-3.0 — inspiração de conceito, sem copiar código), adaptado ao mercado brasileiro e à realidade do investidor brasileiro.
>
> **Telas:**
> 1. **Painel do dia** — Ibovespa, IFIX, dólar, euro, Selic, CDI, IPCA, Bitcoin; variação do dia e gráfico curto de cada um.
> 2. **Minha carteira** — posições reais do usuário (ações, FIIs, Tesouro Direto, CDB, fundos), quantidade, preço médio, valor atual, lucro/prejuízo e % da carteira; gráfico de alocação por classe e por corretora (Rico, XP, Clear, Mercado Pago, BB).
> 3. **Watchlist** — ativos que ele acompanha, com cotação, variação, máxima/mínima do dia e alerta de preço configurável.
> 4. **Proventos** — dividendos e JCP recebidos e a receber, por mês, com calendário de pagamento.
> 5. **Renda fixa** — Tesouro (Selic, IPCA+, Prefixado), CDB/LCI/LCA com % do CDI, vencimentos e simulação de aporte com juros compostos (IR regressivo aplicado).
> 6. **Notícias e agenda** — notícias de mercado/agro e agenda econômica (Copom, IPCA, payroll) resumidas em português.
> 7. **Análise** — botão que gera a análise no padrão Analista Financeiro Sênior (CFA) de 6 seções, só com dados reais da carteira, apontando lacunas sem inventar valores.
>
> **Regras:**
> - Tudo em português brasileiro, valores em R$, datas dd/mm/aaaa.
> - Nunca inventar cotação, posição ou provento: dado ausente aparece como "sem dado" com a fonte e o horário da última atualização.
> - Separar dado real, estimativa e simulação, sempre rotulados.
> - Nenhuma recomendação de compra/venda sem ele pedir; simulação não é recomendação.
> - Sem login de corretora e sem senha: a carteira entra por planilha/extrato que ele já tem ou lançamento manual.
> - Visual de terminal: fundo escuro, números grandes e legíveis no celular, verde/vermelho só para variação, toque fácil.
> - Atualização: cotações com atraso aceitável (15 min) de fonte gratuita; deixar claro o atraso na tela.

## Adaptação ao mercado brasileiro — o que muda em relação ao FinceptTerminal

| FinceptTerminal (original) | Terminal BR |
|---|---|
| Bolsas dos EUA, S&P 500, Nasdaq | B3: Ibovespa, IFIX, ações e FIIs |
| Fed, Treasury, CPI | Banco Central: Selic, Copom, IPCA, CDI |
| Bonds americanos | Tesouro Direto, CDB, LCI/LCA, debêntures |
| Dividendos em dólar | Dividendos + JCP, com IR e data-com |
| Corretoras americanas | Rico, XP, Clear, Mercado Pago, BB |
| Notícias em inglês | Notícias BR + agro (boi, soja, milho, café) |
| Imposto americano | IR regressivo renda fixa; venda de FII 20%, sem isenção; ações 15%, com isenção até R$ 20 mil em vendas no mês; JCP 17,5%; LCI e LCA emitidas a partir de 01/01/2027, 5% |
