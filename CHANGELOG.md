# Changelog — Sávio Finanças 2 Mobile

## 28/12/2026 — Série de prompts 01–06 concluída
- Auditoria técnica completa (Prompt 01) e arquitetura modular proposta (Prompt 02).
- Núcleo financeiro com testes unitários e motor de carteira (Prompt 03): compras/vendas, preço médio, resultado realizado/não realizado, alocação e benchmarks CDI/Ibovespa/IPCA.
- Identidade visual aprovada e implementada: Inter + IBM Plex Mono, temas escuro/claro, dashboard mobile-first.
- Renda fixa profissional (Prompt 04): Tesouro, CDB, LCI/LCA, debêntures, saldo bruto/líquido, IR regressivo, IOF, comparador e simuladores.
- IA financeira (Prompt 05): assistente com dados reais, fatos/estimativas/hipóteses/riscos, histórico e exportação.
- Segurança e qualidade (Prompt 06): revisão documentada, validações, backup exportável, CI e suíte de testes executada com evidência.

Regras permanentes: dado sempre com fonte, data/hora e status; nada simulado como real; fase só avança com aprovação.

## 28/12/2026 — Sávio Finanças Integrado (Comandos 01–09)
- Inventário técnico, design system azul profundo, motor decimal, tipos unificados.
- Dashboard com ocultar valores, carteira integrada com idempotência, IA ampliada, unificação e auditoria final P0–P3.
- Testes: Não comprovado (relatório com data, lista e resultado não publicado). Firebase/PWA/Gemini não adotados, registrados sem simular.

## 28/12/2026 — V2 a V10
- V2/V3: refinamento visual Inter + IBM Plex Mono, mobile-first, navegação inferior, cabeçalho adaptativo.
- Multi-corretora: seletor por instituição, retorno total, comparativo CDI/IPCA/Ibovespa, Laboratório de simulação rotulado.
- V5: rolagem contida, gráficos reais, probabilidades com metodologia e Monte Carlo, filtros reais, alertas com rearme, relatório de auditoria. Testes: Não comprovado.
- V6: importação conferida CSV/OFX com prévia e duplicidades; Drive sem conexão simulada.
- V7: biblioteca de 15 instituições com ícone reutilizável e fallback.
- V8: experiência mobile do Sávio Finanças IA, visual padrão Clear/Rico, seletor corrigido. Testes: Não comprovado.
- V9/V10: aba FINANÇAS (Salário e Rendas, Cartões, Contas, Resumo) e central INVESTIMENTOS, menu agrupado, calendário de movimentações.

## 28–29/12/2026 — Ambientes, contas e cartões
- Ambientes Pessoal (CPF), Empresa (CNPJ) e Visão Consolidada separados no servidor; consolidado só soma para consulta e repasses entre CPF/CNPJ não contam como renda nem despesa.
- Patrimônio líquido = contas + investimentos − faturas em aberto; fatura parcial entra com selo Parcial; limite de cartão fora do patrimônio.
- Conta corrente e conta de investimento separadas por instituição, caixa contado uma vez; logos das instituições com fallback tipográfico.
- Cartões com meses por setas/chips, mini-calendário de fechamento (F) e vencimento (V), compras por fatura e pagamento sem duplicar despesa.

## 28–29/12/2026 — Finance IA (Alfa Serviços)
- Identidade visual Finance IA: símbolo A em SVG, slogan "Gestão Financeira Inteligente", assinatura "Planeje • Controle • Cresça", paleta azul/ciano/verde/roxo/dourado.
- Tela inicial "O que você quer ver?" com 4 opções: Conta Pessoal, Conta Empresarial, Visão Consolidada e Rendas, cada cartão com patrimônio e movimento do mês (entradas, despesas, sobra).
- Olho global esconde todos os valores; sem lançamento aparece "Sem dados", nunca zero inventado.
- Tocar no logo Finance IA abre a tela de ambientes; cartão de patrimônio também na aba Investimentos; segurar numa posição abre a edição dela.

## 28–29/12/2026 — Rendas
- Aba Rendas com lançar/editar/excluir, "Recebi", repetir mensal e repasse entre contas; tabela por fonte × meses igual às planilhas de origem, CPF e CNPJ separados.
- Dividendos, JCP e rendimentos vão para a conta de investimento, fora da Renda.

## 28–29/12/2026 — Despesas
- Aba Despesas ao lado de Rendas: fixas (mesmo valor, valor que muda, parcelada) e variáveis, com filtro e total do mês = Pago + A pagar + No cartão.
- "Para pagar no mês" = contas a pagar + faturas; compra no cartão conta uma vez, pagar a fatura não duplica.
- Geração do mês seguinte sem duplicar; edição com "Só este mês / Este e os próximos"; importação de planilha com prévia editável e anti-duplicação.
- Despesas fixas alimentadas pelos dados do Drive; item sem valor confirmado fica "A confirmar", fora das somas.

Testes do motor financeiro: Não comprovado. Documentação pública sem dados pessoais, saldos ou posições.

## 29/12/2026 — Finance IA partes 1–7 e auditoria
- Ambientes Pessoal, Alfa Serviços e Consolidada separados; consolidada só consulta.
- Letra e tela ajustável, sininho/notificações, avisos de vencimento e boletos por faixa.
- Rendas, Despesas fixas/variáveis, Bancos, Clientes, Retiradas e Gráficos por ambiente.
- Extrato por cartão para escolher, sem duplicar compra e pagamento de fatura.
- Investimentos por corretora: Resumo, Ações e fundos, Renda fixa, Análise, Risco, Filtro, Realocar, Movimentações, Mercado, Proventos e Laboratório.
- Auditoria de telas, fontes e overflow mobile; dado ausente como Sem dados/A confirmar/Parcial.
- Documentação pública sem dados pessoais, valores, clientes, posições ou imagens.

## 29/12/2026 — Sávio Finanças 2 Mobile
- Repositório atualizado com o nome Sávio Finanças 2 Mobile.
- Calendário de pagamentos/agenda e calendário de boletos.
- Cartões movimentáveis e configuração de tamanho de letra.
- Sem aba Lançar.
- Clientes com itens comprados descritos; módulos de análise de investimentos restaurados.
- Documentação pública sem dados pessoais, valores, clientes, posições ou imagens.

## 29/12/2026 — Telas atualizadas
- Prompt de telas atualizadas aplicado com auditoria visual; correção posterior remove novamente a aba Lançar.
- Rendas, Despesas, Boletos, Clientes, Bancos, Retiradas, Gráficos e Investimentos completos por ambiente.
- Avisos de vencimento, letra ajustável e acesso aos dados restrito ao dono.
- Documentação pública sem dados pessoais, valores, clientes, posições ou imagens.

## 29/12/2026 — Ações B3 Fase 1
- Cadastro B3, classificação confirmada, cotação com fonte/atraso e calendário B3.
- Impostos em tabela com vigência editável.
- Fases 2–6 aguardando aprovação.
- Documentação pública sem dados pessoais, valores, clientes, posições ou imagens.

## 30/12/2026 — Ergonomia, visual e cotações
- Auditoria de ergonomia mobile: alvos de toque, fonte/espaçamento, rolagem e aba principal enxuta, com detalhes no sininho de notificações.
- Tela principal no visual de sugestão aprovado: patrimônio, rosca de entradas/despesas, cartões CPF/CNPJ e carteira, sempre com dados reais do dono.
- Investimentos detalhado e organizado por corretora e classe, com posição a posição; redesign da aba CPF/Investimentos.
- Integração de cotações via brapi.dev, uma consulta por código, com fonte, horário e selo de atraso; chave guardada só no servidor do terminal, nunca no código ou neste repositório.
- Documentação pública sem dados pessoais, valores, clientes, posições, imagens ou chaves.

## 30/12/2026 — Fontes de cotação gratuitas e cartão da carteira
- Somente planos gratuitos: intradiário com cache de 30 minutos, fechamento uma vez por dia útil após 18h30, uma consulta por código sem repetir entre corretoras, carteira antes da watchlist e teto mensal com contador visível.
- Reserva com limite diário e teste prévio; Selic/CDI/IPCA do Banco Central uma vez por dia; falha mantém último preço com data e aviso.
- Fonte, data e atraso sempre visíveis; nunca "tempo real"; ativos fora da bolsa fora da conta de consultas.
- Contagem da carteira: investimentos, caixa e proventos a receber em linhas próprias; proventos fora do total até o pagamento.
- Cartão do topo separado em Bolsa, Renda fixa e fundo e Caixa, somando no total; ativo sem custo informado fora do resultado, sem custo inventado.
- Documentação pública sem dados pessoais, valores, clientes, posições, imagens ou chaves.
