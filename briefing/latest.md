# Briefing consolidado — 2026-11-30

_Base 100% publica (CBOT/BCB/CEPEA/NAG/USDA/COT/clima) + notas manuais do consultor._

## O que fazer com este briefing

- **Tratar a fila de julgamento** (camada de LEITURA): rode `python main.py queue`, siga `system/prompts/treat_queue.txt` e escreva so `insights/*.md` (com `vies:`).
- **Sintese narrativa do dia** (opcional): siga `system/prompts/synthesize_daily.txt`.
- Numeros SEMPRE com fonte + data. Aplicar a lente tributaria BR antes de concluir tese de preco.
- NUNCA escrever em numero/indicador/DB/alerts_config — opiniao so vai pra `insights/*.md`.

Notas manuais disponiveis: 0 do consultor · 0 de call.

---

# DADOS PUBLICOS (ultimos 14 dias)

## abiove

- 2026-12-01 | farelo_brasil | estoque_final: 1015.5196837897658 mil_t (ABIOVE projecoes_mensais | farelo | mes 12/2026)
- 2026-12-01 | farelo_brasil | estoque_inicial: 1101.4257219409003 mil_t (ABIOVE projecoes_mensais | farelo | mes 12/2026)
- 2026-12-01 | farelo_brasil | exportacao: 700.0 mil_t (ABIOVE projecoes_mensais | farelo | mes 12/2026)
- 2026-12-01 | farelo_brasil | producao: 1659.0394113036511 mil_t (ABIOVE projecoes_mensais | farelo | mes 12/2026)
- 2026-12-01 | oleo_brasil | estoque_final: 291.87935176989765 mil_t (ABIOVE projecoes_mensais | oleo | mes 12/2026)
- 2026-12-01 | oleo_brasil | estoque_inicial: 315.25442492998815 mil_t (ABIOVE projecoes_mensais | oleo | mes 12/2026)
- 2026-12-01 | oleo_brasil | producao: 415.1871689782802 mil_t (ABIOVE projecoes_mensais | oleo | mes 12/2026)
- 2026-12-01 | soja_brasil | esmagamento: 2203.5374323262477 mil_t (ABIOVE projecoes_mensais | soja | mes 12/2026)
- 2026-12-01 | soja_brasil | estoque_final: 1889.9122826199473 mil_t (ABIOVE projecoes_mensais | soja | mes 12/2026)
- 2026-12-01 | soja_brasil | estoque_inicial: 3658.9889445987023 mil_t (ABIOVE projecoes_mensais | soja | mes 12/2026)

---

## anec

- 2026-11-30 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-29 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-28 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-27 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-26 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-25 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-24 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-23 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-22 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-21 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-20 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-19 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)
- 2026-11-18 | anec | links_relatorios: 0.0 count (Nenhum link de relatorio encontrado na pagina /estatisticas/. Estrutura pode ter mudado.)

---

## bcb

- 2026-11-27 | eur_brl_ptax | valor: 6.0646 BRL/EUR (sgs=21619)
- 2026-11-27 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-27 | usd_brl_ptax | valor: 5.543 BRL/USD (sgs=1)
- 2026-11-26 | eur_brl_ptax | valor: 6.3041 BRL/EUR (sgs=21619)
- 2026-11-26 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-26 | usd_brl_ptax | valor: 5.7446 BRL/USD (sgs=1)
- 2026-11-25 | eur_brl_ptax | valor: 6.4413 BRL/EUR (sgs=21619)
- 2026-11-25 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-25 | usd_brl_ptax | valor: 5.8825 BRL/USD (sgs=1)
- 2026-11-24 | eur_brl_ptax | valor: 6.426 BRL/EUR (sgs=21619)
- 2026-11-24 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-24 | usd_brl_ptax | valor: 5.8573 BRL/USD (sgs=1)
- 2026-11-23 | eur_brl_ptax | valor: 6.5076 BRL/EUR (sgs=21619)
- 2026-11-23 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-23 | usd_brl_ptax | valor: 5.9708 BRL/USD (sgs=1)
- 2026-11-19 | eur_brl_ptax | valor: 6.4672 BRL/EUR (sgs=21619)
- 2026-11-19 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-19 | usd_brl_ptax | valor: 5.8889 BRL/USD (sgs=1)
- 2026-11-18 | eur_brl_ptax | valor: 6.372 BRL/EUR (sgs=21619)
- 2026-11-18 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-18 | usd_brl_ptax | valor: 5.8102 BRL/USD (sgs=1)
- 2026-11-17 | eur_brl_ptax | valor: 6.3659 BRL/EUR (sgs=21619)
- 2026-11-17 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-17 | usd_brl_ptax | valor: 5.7851 BRL/USD (sgs=1)
- 2026-11-16 | eur_brl_ptax | valor: 6.3102 BRL/EUR (sgs=21619)
- 2026-11-16 | selic_diaria | valor: 0.050788 % a.a. (sgs=11)
- 2026-11-16 | usd_brl_ptax | valor: 5.7324 BRL/USD (sgs=1)

---

## cftc_cot

- 2026-11-17 | farelo_cbot | managed_money_long: 121043.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | farelo_cbot | managed_money_net: 80610.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE — long - short)
- 2026-11-17 | farelo_cbot | managed_money_short: 40433.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | farelo_cbot | open_interest: 586450.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | farelo_cbot | producer_long: 90581.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | farelo_cbot | producer_short: 337150.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | farelo_cbot | swap_long: 119778.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | farelo_cbot | swap_short: 10762.0 contratos (SOYBEAN MEAL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | oleo_cbot | managed_money_long: 81049.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | oleo_cbot | managed_money_net: 15134.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE — long - short)
- 2026-11-17 | oleo_cbot | managed_money_short: 65915.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | oleo_cbot | open_interest: 612107.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | oleo_cbot | producer_long: 179907.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | oleo_cbot | producer_short: 300504.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | oleo_cbot | swap_long: 98533.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | oleo_cbot | swap_short: 5070.0 contratos (SOYBEAN OIL - CHICAGO BOARD OF TRADE)
- 2026-11-17 | soja_cbot | managed_money_long: 170322.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE)
- 2026-11-17 | soja_cbot | managed_money_net: 113630.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE — long - short)
- 2026-11-17 | soja_cbot | managed_money_short: 56692.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE)
- 2026-11-17 | soja_cbot | open_interest: 997948.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE)
- 2026-11-17 | soja_cbot | producer_long: 335993.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE)
- 2026-11-17 | soja_cbot | producer_short: 549418.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE)
- 2026-11-17 | soja_cbot | swap_long: 129138.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE)
- 2026-11-17 | soja_cbot | swap_short: 41860.0 contratos (SOYBEANS - CHICAGO BOARD OF TRADE)

---

## cme_cbot

- 2026-11-30 | heating_oil_cbot | abertura: 3.664599895477295 USD/galão (ticker=HO=F)
- 2026-11-30 | heating_oil_cbot | fechamento: 3.6802000999450684 USD/galão (ticker=HO=F)
- 2026-11-30 | heating_oil_cbot | maxima: 3.6851999759674072 USD/galão (ticker=HO=F)
- 2026-11-30 | heating_oil_cbot | minima: 3.660399913787842 USD/galão (ticker=HO=F)
- 2026-11-30 | heating_oil_cbot | volume: 304.0 contratos (ticker=HO=F)
- 2026-11-29 | heating_oil_cbot | abertura: 3.664599895477295 USD/galão (ticker=HO=F)
- 2026-11-29 | heating_oil_cbot | fechamento: 3.6712000370025635 USD/galão (ticker=HO=F)
- 2026-11-29 | heating_oil_cbot | maxima: 3.679500102996826 USD/galão (ticker=HO=F)
- 2026-11-29 | heating_oil_cbot | minima: 3.660399913787842 USD/galão (ticker=HO=F)
- 2026-11-29 | heating_oil_cbot | volume: 72.0 contratos (ticker=HO=F)
- 2026-11-27 | farelo_cbot | abertura: 361.6000061035156 USD/short_ton (ticker=ZMF27.CBT)
- 2026-11-27 | farelo_cbot | fechamento: 362.29998779296875 USD/short_ton (ticker=ZMF27.CBT)
- 2026-11-27 | farelo_cbot | fechamento_F27: 362.29998779296875 USD/short_ton (ticker=ZMF27.CBT venc=jan/27)
- 2026-11-27 | farelo_cbot | fechamento_H27: 360.79998779296875 USD/short_ton (ticker=ZMH27.CBT venc=mar/27)
- 2026-11-27 | farelo_cbot | fechamento_K27: 361.29998779296875 USD/short_ton (ticker=ZMK27.CBT venc=mai/27)
- 2026-11-27 | farelo_cbot | fechamento_N27: 362.79998779296875 USD/short_ton (ticker=ZMN27.CBT venc=jul/27)
- 2026-11-27 | farelo_cbot | fechamento_Q27: 360.0 USD/short_ton (ticker=ZMQ27.CBT venc=ago/27)
- 2026-11-27 | farelo_cbot | fechamento_Z26: 366.29998779296875 USD/short_ton (ticker=ZMZ26.CBT venc=dez/26)
- 2026-11-27 | farelo_cbot | maxima: 368.20001220703125 USD/short_ton (ticker=ZMF27.CBT)
- 2026-11-27 | farelo_cbot | minima: 361.1000061035156 USD/short_ton (ticker=ZMF27.CBT)
- 2026-11-27 | farelo_cbot | volume: 94010.0 contratos (ticker=ZMF27.CBT)
- 2026-11-27 | heating_oil_cbot | abertura: 3.6988000869750977 USD/galão (ticker=HO=F)
- 2026-11-27 | heating_oil_cbot | fechamento: 3.7144999504089355 USD/galão (ticker=HO=F)
- 2026-11-27 | heating_oil_cbot | maxima: 3.812000036239624 USD/galão (ticker=HO=F)
- 2026-11-27 | heating_oil_cbot | minima: 3.6730000972747803 USD/galão (ticker=HO=F)
- 2026-11-27 | heating_oil_cbot | volume: 15178.0 contratos (ticker=HO=F)
- 2026-11-27 | oleo_cbot | abertura: 58.68000030517578 USD_cts/lb (ticker=ZLF27.CBT)
- 2026-11-27 | oleo_cbot | fechamento: 59.290000915527344 USD_cts/lb (ticker=ZLF27.CBT)
- 2026-11-27 | oleo_cbot | fechamento_F27: 59.290000915527344 USD_cts/lb (ticker=ZLF27.CBT venc=jan/27)
- 2026-11-27 | oleo_cbot | fechamento_H27: 59.810001373291016 USD_cts/lb (ticker=ZLH27.CBT venc=mar/27)
- 2026-11-27 | oleo_cbot | fechamento_K27: 60.29999923706055 USD_cts/lb (ticker=ZLK27.CBT venc=mai/27)
- 2026-11-27 | oleo_cbot | fechamento_N27: 60.58000183105469 USD_cts/lb (ticker=ZLN27.CBT venc=jul/27)
- 2026-11-27 | oleo_cbot | fechamento_Q27: 60.439998626708984 USD_cts/lb (ticker=ZLQ27.CBT venc=ago/27)
- 2026-11-27 | oleo_cbot | fechamento_Z26: 58.86000061035156 USD_cts/lb (ticker=ZLZ26.CBT venc=dez/26)
- 2026-11-27 | oleo_cbot | maxima: 59.83000183105469 USD_cts/lb (ticker=ZLF27.CBT)
- 2026-11-27 | oleo_cbot | minima: 58.41999816894531 USD_cts/lb (ticker=ZLF27.CBT)
- 2026-11-27 | oleo_cbot | volume: 67601.0 contratos (ticker=ZLF27.CBT)
- 2026-11-27 | soja_cbot | abertura: 1255.0 USD/bushel (ticker=ZSF27.CBT)
- 2026-11-27 | soja_cbot | fechamento: 1266.25 USD/bushel (ticker=ZSF27.CBT)
- 2026-11-27 | soja_cbot | fechamento_F27: 1266.25 USD/bushel (ticker=ZSF27.CBT venc=jan/27)
- 2026-11-27 | soja_cbot | fechamento_H27: 1267.75 USD/bushel (ticker=ZSH27.CBT venc=mar/27)
- 2026-11-27 | soja_cbot | fechamento_K27: 1272.5 USD/bushel (ticker=ZSK27.CBT venc=mai/27)
- 2026-11-27 | soja_cbot | fechamento_N27: 1275.75 USD/bushel (ticker=ZSN27.CBT venc=jul/27)
- 2026-11-27 | soja_cbot | fechamento_Q27: 1255.25 USD/bushel (ticker=ZSQ27.CBT venc=ago/27)
- 2026-11-27 | soja_cbot | maxima: 1273.5 USD/bushel (ticker=ZSF27.CBT)
- 2026-11-27 | soja_cbot | minima: 1254.5 USD/bushel (ticker=ZSF27.CBT)
- 2026-11-27 | soja_cbot | volume: 118969.0 contratos (ticker=ZSF27.CBT)
- 2026-11-26 | heating_oil_cbot | abertura: 3.65310001373291 USD/galão (ticker=HO=F)
- 2026-11-26 | heating_oil_cbot | fechamento: 3.6991000175476074 USD/galão (ticker=HO=F)
- 2026-11-26 | heating_oil_cbot | maxima: 3.709199905395508 USD/galão (ticker=HO=F)

---

## indicators

- 2026-11-30 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-30 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-29 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-29 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-28 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-28 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-27 | biodiesel_us | custo_oleo_usd_galao: 4.4468 USD/galão (7.5 lb × óleo 59.29 cts/lb)
- 2026-11-27 | biodiesel_us | margem_usd_galao: 1.6327 USD/galão (receita 6.88 (HO 3.71 + 1.5×RIN 2.11) − custo 5.25 (óleo 4.45 + ind 0.80))
- 2026-11-27 | biodiesel_us | receita_usd_galao: 6.8795 USD/galão (HO 3.71 + 1.5×RIN 2.11)
- 2026-11-27 | complexo_soja | crush_margin_usd_bu: 1.83 USD/bushel (Board Crush: farelo 362.30 + oleo 59.29 − soja 1266.25)
- 2026-11-27 | complexo_soja | far_soj_ratio_pct: 85.84 % (farelo 362.30/sht ÷ (soja 1266.25cts × 33.33) — <80 abundante, >=87 apertado)
- 2026-11-27 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-27 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-27 | complexo_soja | oil_meal_spread_usd_bu: -1.4487 USD/bushel (Oleo - Farelo (positivo = oleo manda))
- 2026-11-27 | complexo_soja | oil_share_pct: 45.0 % (valor oleo 6.52 / total 14.49)
- 2026-11-27 | soja_paridade_br | brl_saca_paridade: 154.74 BRL/saca60kg (CBOT 1266.25 cts × USD/BRL 5.5430 (sem basis))
- 2026-11-26 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-26 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-25 | biodiesel_us | custo_oleo_usd_galao: 4.3777 USD/galão (7.5 lb × óleo 58.37 cts/lb)
- 2026-11-25 | biodiesel_us | margem_usd_galao: 1.6898 USD/galão (receita 6.87 (HO 3.70 + 1.5×RIN 2.11) − custo 5.18 (óleo 4.38 + ind 0.80))
- 2026-11-25 | biodiesel_us | receita_usd_galao: 6.8675 USD/galão (HO 3.70 + 1.5×RIN 2.11)
- 2026-11-25 | complexo_soja | crush_margin_usd_bu: 1.8589 USD/bushel (Board Crush: farelo 358.10 + oleo 58.37 − soja 1244.00)
- 2026-11-25 | complexo_soja | far_soj_ratio_pct: 86.36 % (farelo 358.10/sht ÷ (soja 1244.00cts × 33.33) — <80 abundante, >=87 apertado)
- 2026-11-25 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-25 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-25 | complexo_soja | oil_meal_spread_usd_bu: -1.4575 USD/bushel (Oleo - Farelo (positivo = oleo manda))
- 2026-11-25 | complexo_soja | oil_share_pct: 44.9 % (valor oleo 6.42 / total 14.30)
- 2026-11-25 | soja_paridade_br | brl_saca_paridade: 161.33 BRL/saca60kg (CBOT 1244.00 cts × USD/BRL 5.8825 (sem basis))
- 2026-11-24 | biodiesel_us | custo_oleo_usd_galao: 4.374 USD/galão (7.5 lb × óleo 58.32 cts/lb)
- 2026-11-24 | biodiesel_us | margem_usd_galao: 1.694 USD/galão (receita 6.87 (HO 3.70 + 1.5×RIN 2.11) − custo 5.17 (óleo 4.37 + ind 0.80))
- 2026-11-24 | biodiesel_us | receita_usd_galao: 6.868 USD/galão (HO 3.70 + 1.5×RIN 2.11)
- 2026-11-24 | complexo_soja | crush_margin_usd_bu: 1.7994 USD/bushel (Board Crush: farelo 351.10 + oleo 58.32 − soja 1234.00)
- 2026-11-24 | complexo_soja | far_soj_ratio_pct: 85.36 % (farelo 351.10/sht ÷ (soja 1234.00cts × 33.33) — <80 abundante, >=87 apertado)
- 2026-11-24 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-24 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-24 | complexo_soja | oil_meal_spread_usd_bu: -1.309 USD/bushel (Oleo - Farelo (positivo = oleo manda))
- 2026-11-24 | complexo_soja | oil_share_pct: 45.37 % (valor oleo 6.42 / total 14.14)
- 2026-11-24 | soja_paridade_br | brl_saca_paridade: 159.35 BRL/saca60kg (CBOT 1234.00 cts × USD/BRL 5.8573 (sem basis))
- 2026-11-23 | biodiesel_us | custo_oleo_usd_galao: 4.4662 USD/galão (7.5 lb × óleo 59.55 cts/lb)
- 2026-11-23 | biodiesel_us | margem_usd_galao: 1.5963 USD/galão (receita 6.86 (HO 3.70 + 1.5×RIN 2.11) − custo 5.27 (óleo 4.47 + ind 0.80))
- 2026-11-23 | biodiesel_us | receita_usd_galao: 6.8625 USD/galão (HO 3.70 + 1.5×RIN 2.11)
- 2026-11-23 | complexo_soja | crush_margin_usd_bu: 1.842 USD/bushel (Board Crush: farelo 344.50 + oleo 59.55 − soja 1228.75)
- 2026-11-23 | complexo_soja | far_soj_ratio_pct: 84.11 % (farelo 344.50/sht ÷ (soja 1228.75cts × 33.33) — <80 abundante, >=87 apertado)
- 2026-11-23 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-23 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))
- 2026-11-23 | complexo_soja | oil_meal_spread_usd_bu: -1.0285 USD/bushel (Oleo - Farelo (positivo = oleo manda))
- 2026-11-23 | complexo_soja | oil_share_pct: 46.36 % (valor oleo 6.55 / total 14.13)
- 2026-11-23 | soja_paridade_br | brl_saca_paridade: 161.74 BRL/saca60kg (CBOT 1228.75 cts × USD/BRL 5.9708 (sem basis))
- 2026-11-22 | complexo_soja | indice_sobra_farelo: 25.0 0-100 (sem sobra relevante (1/4 condições))
- 2026-11-22 | complexo_soja | indice_suporte_oleo: 60.0 0-100 (suporte relevante (3/5 condições))

---

## inmet

- 2026-11-30 | cascavel_pr | temp_max_manha: 28.0 C (Cascavel/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | cascavel_pr | temp_max_noite: 28.0 C (Cascavel/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | cascavel_pr | temp_max_tarde: 28.0 C (Cascavel/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | cascavel_pr | temp_min_manha: 19.0 C (Cascavel/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | cascavel_pr | temp_min_noite: 19.0 C (Cascavel/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | cascavel_pr | temp_min_tarde: 19.0 C (Cascavel/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | cuiaba_mt | temp_max_manha: 37.0 C (Cuiaba/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | cuiaba_mt | temp_max_noite: 37.0 C (Cuiaba/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | cuiaba_mt | temp_max_tarde: 37.0 C (Cuiaba/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | cuiaba_mt | temp_min_manha: 23.0 C (Cuiaba/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | cuiaba_mt | temp_min_noite: 23.0 C (Cuiaba/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | cuiaba_mt | temp_min_tarde: 23.0 C (Cuiaba/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | lucas_rio_verde_mt | temp_max_manha: 33.0 C (Lucas do Rio Verde/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | lucas_rio_verde_mt | temp_max_noite: 33.0 C (Lucas do Rio Verde/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | lucas_rio_verde_mt | temp_max_tarde: 33.0 C (Lucas do Rio Verde/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | lucas_rio_verde_mt | temp_min_manha: 23.0 C (Lucas do Rio Verde/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | lucas_rio_verde_mt | temp_min_noite: 23.0 C (Lucas do Rio Verde/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | lucas_rio_verde_mt | temp_min_tarde: 23.0 C (Lucas do Rio Verde/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | maringa_pr | temp_max_manha: 29.0 C (Maringa/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | maringa_pr | temp_max_noite: 29.0 C (Maringa/PR — Muitas nuvens com pancadas de chuva e trovoadas)
- 2026-11-30 | maringa_pr | temp_max_tarde: 29.0 C (Maringa/PR — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | maringa_pr | temp_min_manha: 21.0 C (Maringa/PR — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | maringa_pr | temp_min_noite: 21.0 C (Maringa/PR — Muitas nuvens com pancadas de chuva e trovoadas)
- 2026-11-30 | maringa_pr | temp_min_tarde: 21.0 C (Maringa/PR — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | passo_fundo_rs | temp_max_manha: 29.0 C (Passo Fundo/RS — Muitas nuvens)
- 2026-11-30 | passo_fundo_rs | temp_max_noite: 29.0 C (Passo Fundo/RS — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | passo_fundo_rs | temp_max_tarde: 29.0 C (Passo Fundo/RS — Muitas nuvens com pancadas de chuva e trovoadas)
- 2026-11-30 | passo_fundo_rs | temp_min_manha: 17.0 C (Passo Fundo/RS — Muitas nuvens)
- 2026-11-30 | passo_fundo_rs | temp_min_noite: 17.0 C (Passo Fundo/RS — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | passo_fundo_rs | temp_min_tarde: 17.0 C (Passo Fundo/RS — Muitas nuvens com pancadas de chuva e trovoadas)
- 2026-11-30 | rio_verde_go | temp_max_manha: 33.0 C (Rio Verde/GO — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | rio_verde_go | temp_max_noite: 33.0 C (Rio Verde/GO — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | rio_verde_go | temp_max_tarde: 33.0 C (Rio Verde/GO — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | rio_verde_go | temp_min_manha: 20.0 C (Rio Verde/GO — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | rio_verde_go | temp_min_noite: 20.0 C (Rio Verde/GO — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | rio_verde_go | temp_min_tarde: 20.0 C (Rio Verde/GO — Muitas nuvens com possibilidade de chuva isolada)
- 2026-11-30 | sinop_mt | temp_max_manha: 33.0 C (Sinop/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sinop_mt | temp_max_noite: 33.0 C (Sinop/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sinop_mt | temp_max_tarde: 33.0 C (Sinop/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sinop_mt | temp_min_manha: 23.0 C (Sinop/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sinop_mt | temp_min_noite: 23.0 C (Sinop/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sinop_mt | temp_min_tarde: 23.0 C (Sinop/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sorriso_mt | temp_max_manha: 32.0 C (Sorriso/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sorriso_mt | temp_max_noite: 32.0 C (Sorriso/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sorriso_mt | temp_max_tarde: 32.0 C (Sorriso/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sorriso_mt | temp_min_manha: 23.0 C (Sorriso/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sorriso_mt | temp_min_noite: 23.0 C (Sorriso/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-30 | sorriso_mt | temp_min_tarde: 23.0 C (Sorriso/MT — Muitas nuvens com pancadas de chuva e trovoadas isoladas)
- 2026-11-29 | cascavel_pr | temp_max_manha: 27.0 C (Cascavel/PR — Poucas nuvens)
- 2026-11-29 | cascavel_pr | temp_max_noite: 27.0 C (Cascavel/PR — Muitas nuvens com possibilidade de chuva isolada)

---

## mpob

- 2026-11-30 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-29 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-28 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-27 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-26 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-25 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-24 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-23 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-22 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-21 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-20 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-19 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-18 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-17 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)
- 2026-11-16 | palma_malasia | page_fetched: 3209.0 chars (MPOB acessivel mas parser nao extraiu numeros — verificar estrutura.)

---

## noaa_cpc

- 2026-11-30 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-29 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-28 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-27 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-26 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-25 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-24 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-23 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-22 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-21 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-20 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-19 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-18 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-17 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)
- 2026-11-16 | enso | status: 0.0 categorico (ENSO Alert: El Niño Advisory)

---

## nopa

- 2026-11-30 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-29 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-28 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-27 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-26 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-25 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-24 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-23 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-22 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-21 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-20 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-19 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-18 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-17 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)
- 2026-11-16 | nopa | monthly_status: 0.0 bool (NOPA Monthly Crush Reports requerem membership pagante. Dado mensal disponivel via StoneX 'Semanal de Oleos Vegetais' (que cita NOPA mensal nas analises).)

---

## noticias_rss

- 2026-11-30 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-29 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-28 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-27 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-26 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-25 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-24 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-23 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-22 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-21 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-20 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-19 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-18 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-17 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))
- 2026-11-16 | noticias | items_fetched: 0.0 items (0 items lidos, 0 mantidos (soja/farelo/oleo))

---

# FORECASTS ATIVOS (bandas estatisticas)

Bandas calculadas via MA20+volatilidade+slope curto. Claude Code DEVE refinar com drivers fundamentais.

| Geracao | Horizonte | Alvo | Commodity | Spot ref | Baixo | Central | Alto | Vies |
|---|---|---|---|---|---|---|---|---|
| 2026-11-30 | 7d | 2026-12-07 | farelo_cbot | 362.30 | 352.75 | 371.13 | 389.51 | altista |
| 2026-11-30 | 7d | 2026-12-07 | oleo_cbot | 59.29 | 54.47 | 57.33 | 60.20 | baixista |
| 2026-11-30 | 7d | 2026-12-07 | soja_cbot | 1266.25 | 1223.99 | 1270.91 | 1317.83 | lateral |
| 2026-11-30 | 30d | 2026-12-30 | farelo_cbot | 362.30 | 369.77 | 407.83 | 445.89 | altista |
| 2026-11-30 | 30d | 2026-12-30 | oleo_cbot | 59.29 | 44.28 | 50.20 | 56.12 | baixista |
| 2026-11-30 | 30d | 2026-12-30 | soja_cbot | 1266.25 | 1200.41 | 1297.54 | 1394.68 | altista |
| 2026-11-29 | 7d | 2026-12-06 | farelo_cbot | 362.30 | 352.75 | 371.13 | 389.51 | altista |
| 2026-11-29 | 7d | 2026-12-06 | oleo_cbot | 59.29 | 54.47 | 57.33 | 60.20 | baixista |
| 2026-11-29 | 7d | 2026-12-06 | soja_cbot | 1266.25 | 1223.99 | 1270.91 | 1317.83 | lateral |
| 2026-11-29 | 30d | 2026-12-29 | farelo_cbot | 362.30 | 369.77 | 407.83 | 445.89 | altista |
| 2026-11-29 | 30d | 2026-12-29 | oleo_cbot | 59.29 | 44.28 | 50.20 | 56.12 | baixista |
| 2026-11-29 | 30d | 2026-12-29 | soja_cbot | 1266.25 | 1200.41 | 1297.54 | 1394.68 | altista |
| 2026-11-28 | 7d | 2026-12-05 | farelo_cbot | 362.30 | 352.75 | 371.13 | 389.51 | altista |
| 2026-11-28 | 7d | 2026-12-05 | oleo_cbot | 59.29 | 54.47 | 57.33 | 60.20 | baixista |
| 2026-11-28 | 7d | 2026-12-05 | soja_cbot | 1266.25 | 1223.99 | 1270.91 | 1317.83 | lateral |
| 2026-11-28 | 30d | 2026-12-28 | farelo_cbot | 362.30 | 369.77 | 407.83 | 445.89 | altista |
| 2026-11-28 | 30d | 2026-12-28 | oleo_cbot | 59.29 | 44.28 | 50.20 | 56.12 | baixista |
| 2026-11-28 | 30d | 2026-12-28 | soja_cbot | 1266.25 | 1200.41 | 1297.54 | 1394.68 | altista |
| 2026-11-27 | 7d | 2026-12-04 | farelo_cbot | 362.30 | 345.97 | 364.20 | 382.42 | altista |
| 2026-11-27 | 7d | 2026-12-04 | oleo_cbot | 59.29 | 53.85 | 56.59 | 59.34 | baixista |
| 2026-11-27 | 7d | 2026-12-04 | soja_cbot | 1266.25 | 1202.00 | 1245.89 | 1289.79 | lateral |
| 2026-11-27 | 30d | 2026-12-27 | farelo_cbot | 362.30 | 353.56 | 391.29 | 429.01 | altista |
| 2026-11-27 | 30d | 2026-12-27 | oleo_cbot | 59.29 | 44.06 | 49.74 | 55.42 | baixista |
| 2026-11-27 | 30d | 2026-12-27 | soja_cbot | 1266.25 | 1167.39 | 1258.27 | 1349.15 | altista |

---


---

# Fila de julgamento — 2026-11-30

**9 item(ns).** Frase-gatilho: "lê a fila de julgamento e trata"

## 🔴 [nivel_tese] soja_cbot fechou em 1266.25 — acima da resistencia 1180.00
- id: `alerta-quebra_resistencia-soja_cbot-2026-11-27`
- fato: soja_cbot = 1266.25 vs nivel 1180.00 (2026-11-27)
- refs: soja_cbot
- leitura: Confirma ou muda a tese? O que voce faria diferente sabendo disso?

## 🔴 [nivel_tese] oleo_cbot fechou em 59.29 — abaixo do suporte 72.00
- id: `alerta-quebra_suporte-oleo_cbot-2026-11-27`
- fato: oleo_cbot = 59.29 vs nivel 72.00 (2026-11-27)
- refs: oleo_cbot
- leitura: Confirma ou muda a tese? O que voce faria diferente sabendo disso?

## 🔴 [nivel_tese] farelo_cbot fechou em 362.30 — acima da resistencia 325.00
- id: `alerta-quebra_resistencia-farelo_cbot-2026-11-27`
- fato: farelo_cbot = 362.30 vs nivel 325.00 (2026-11-27)
- refs: farelo_cbot
- leitura: Confirma ou muda a tese? O que voce faria diferente sabendo disso?

## 🔴 [nivel_tese] usd_brl_ptax fechou em 5.54 — acima da resistencia 5.30
- id: `alerta-quebra_resistencia-usd_brl_ptax-2026-11-27`
- fato: usd_brl_ptax = 5.54 vs nivel 5.30 (2026-11-27)
- refs: usd_brl_ptax
- leitura: Confirma ou muda a tese? O que voce faria diferente sabendo disso?

## 🔴 [nivel_tese] usd_brl_ptax variou -3.51% no dia (de 5.74 para 5.54)
- id: `alerta-movimento_forte-usd_brl_ptax-2026-11-27`
- fato: usd_brl_ptax = 5.54 vs nivel 5.74 (2026-11-27)
- refs: usd_brl_ptax
- leitura: Confirma ou muda a tese? O que voce faria diferente sabendo disso?

## 🔴 [nivel_tese] complexo_soja fechou em 1.83 — abaixo do suporte 2.50
- id: `alerta-quebra_suporte-complexo_soja-2026-11-27`
- fato: complexo_soja = 1.83 vs nivel 2.50 (2026-11-27)
- refs: complexo_soja
- leitura: Confirma ou muda a tese? O que voce faria diferente sabendo disso?

## 🔴 [revisao] Revisao D+7 VENCIDA: Ratio Far/Soj 81,4% + FOB export zerado — spread far÷so
- id: `revisao-2026-06-11_ratio-81-prepara-janela-de-tranches-farelo-D+7`
- fato: D+7 2026-06-18 — ratio fechou <80%? WASDE mudou o quadro? NOPA confirmou crush?
- refs: farelo,ratio-far-soj,spread
- leitura: A tese se confirmou? Atualizar status/insight.

## 🔴 [revisao] Revisao D+90 VENCIDA: Ratio Far/Soj 81,4% + FOB export zerado — spread far÷so
- id: `revisao-2026-06-11_ratio-81-prepara-janela-de-tranches-farelo-D+90`
- fato: D+90 2026-09-09 — o spread far÷soj reverteu ou seguiu comprimindo? O viés baixista no farelo se co
- refs: farelo,ratio-far-soj,spread
- leitura: A tese se confirmou? Atualizar status/insight.

## 🟡 [release] NOPA novo (2026-11-30)
- id: `release-nopa-2026-11-30`
- fato: fonte nopa com data 2026-11-30 — coletado, ainda nao interpretado
- refs: complexo_soja
- leitura: O numero muda o balanco/tese? Algo relevante pro farelo?

---
Trate só 🔴/🟡. Saída = `insights/*.md` (formato de generate_insights.txt, com `vies:`). Cite o `id` da fila no corpo do insight. Máx 1-3. Não duplicar insight recente.
