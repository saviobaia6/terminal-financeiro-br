# Sávio Finanças 2 Mobile

Terminal financeiro pessoal para celular — Sávio Finanças 2 Mobile, inspirado no [FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) (inspiração de conceito, sem cópia de código) e adaptado ao mercado brasileiro.

Identidade **Finance IA**, da Alfa Serviços — Gestão Financeira Inteligente. Planeje • Controle • Cresça.

## Ambientes

- **Conta Pessoal (CPF)**, **Conta Empresarial (CNPJ)** e **Visão Consolidada (CPF + CNPJ)**, separados; o consolidado só soma para consulta e repasses entre CPF/CNPJ não são renda nem despesa.
- Tela inicial "O que você quer ver?" com 4 opções (Pessoal, Empresarial, Consolidada e Rendas), patrimônio e movimento do mês em cada cartão.
- Patrimônio líquido = contas + investimentos − faturas em aberto. Fatura parcial entra com selo Parcial; limite de cartão fora do patrimônio.

## Telas

1. **Início** — patrimônio líquido, resultado, contas, cartões e investido, com olho para esconder valores.
2. **Finanças** — Rendas (salários e entradas por fonte × meses, CPF/CNPJ separados), Despesas (fixas e variáveis, Pago + A pagar + No cartão), Contas, Cartões com faturas mês a mês e calendário.
3. **Investimentos** — posições por corretora (ações, FIIs, Tesouro, CDB, fundos), preço médio, retorno total com proventos, alocação e edição ao segurar na posição.
4. **Mercado** — Ibovespa, IFIX, dólar, euro, Selic, CDI, IPCA e Bitcoin, com fonte e horário da cotação.
5. **Proventos** — dividendos, JCP e rendimentos recebidos e a receber, creditados na conta de investimento.
6. **Renda fixa** — Tesouro, CDB/LCI/LCA, vencimentos e simulador de juros compostos com IR regressivo.
7. **Laboratório** — simulação rotulada, sem alterar a carteira real.
8. **Análise** — relatório em 6 seções no padrão de analista financeiro, só com dados reais da carteira.

## Princípios

- Português brasileiro, valores em R$, datas dd/mm/aaaa.
- Nenhum dado inventado: cotação, posição ou provento ausente aparece como "sem dado", com fonte e última atualização.
- Dado real, estimativa e simulação sempre rotulados. Simulação não é recomendação de investimento.
- Sem login de corretora: a carteira entra por lançamento manual ou extrato.
- Cotações gratuitas com atraso (~15 min), rotulado na tela.

## Comando de criação

O prompt/comando usado para especificar o terminal está em [COMANDO.md](COMANDO.md).

## Atualização 29/12/2026

Finance IA com ambientes separados, boletos/avisos, extrato por cartão e terminal de investimentos por corretora. Este repositório contém só documentação pública, sem dados pessoais, valores, clientes, posições ou imagens.

## Telas atualizadas (29/12/2026)

- Ambientes Pessoal, Alfa Serviços e Consolidada (só consulta), sem aba Lançar: lançamentos pelos formulários de cada tela.
- Rendas Lista/Por mês com tabela fonte × meses; Despesas por mês; Boletos em calendário/lista com ficha; Clientes com itens comprados; Bancos, Retiradas e Gráficos.
- Investimentos por corretora com Análise, Risco, Filtro, Realocar, Movimentações, Mercado, Proventos e Laboratório.
- Cartões movimentáveis, tamanho de letra configurável, sininho de avisos e olho para esconder valores.
- Acesso aos dados restrito ao dono; documentação pública sem dados pessoais, valores, clientes, posições ou imagens.

## Ações B3 — Fase 1 (29/12/2026)

- Cadastro B3 por ativo: nome, classe, setor, situação com data e códigos antigos; fracionário soma no lote padrão.
- Classificação confirmada pelo usuário, sem inferir classe só pelo final do código.
- Cotação com variação, máxima/mínima, fonte e selo Com atraso/Fechamento/Fechado pelo calendário da B3, nunca tempo real.
- Tabela de impostos com vigência, editável, fora do código.
- Fases seguintes só com aprovação. Documentação pública sem dados pessoais, valores, clientes, posições ou imagens.

## Atualização 02/01/2027 — Etapa B tipografia

- Etapa A aprovada: fonte Inter, tema escuro, escala de letra em rem.
- Etapa B grupo 1 aprovado pelo usuário: Despesas, Rendas, Boletos e Calendário, só tamanhos de letra.
- Etapa B grupo 2 aplicado e parado para conferência no celular: Início nos três ambientes, cabeçalho, menu e avisos.
- Escala: patrimônio 1.75rem, título de tela 1.375rem, título de cartão 1.0625rem, listas/valores 1rem, secundário 0.875rem, rótulo mínimo 0.8125rem.
- Valor nunca cortado; em tela estreita com letra Maior, menu/seletor encolhe e valor desce inteiro quando necessário.
- Sem aba Lançar. Sem mexer cálculos, dados, lógica de rolagem ou funções nesta etapa.
- Extratos sendo atualizados e unificados por instituição, conta corrente separada de investimento/cofrinhos, itens parciais marcados.
- Grupos seguintes só após aprovação: Clientes/Retiradas/Gráficos/Importar/Configurações, depois Contas/Cartões e Investimentos.
- Documentação pública sem dados pessoais, valores, clientes, posições, extratos ou chaves.
