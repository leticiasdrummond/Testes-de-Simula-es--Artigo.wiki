Alguns dos resultados grados estão escondidos na pasta: 
vamos ver o que temos aqui!

baixo está o levantamento das modelagens no repositório, a seleção das que permitem análise conjunta de cenários rodoviários e a descrição gráfica de cada imagem (com a formulação matemática usada nos códigos que as geraram).

Levantamento de modelagens no repositório
Simulação de filas e demanda VE (determinística/estocástica)
simulacao_eletroposto_ve.py — gera perfis de chegada, filas, potência e métricas operacionais.
Análise de cenários rodoviários (corredores)
analise_secao_3_2_rodovia.py — aplica a simulação a Dutra, Anhanguera‑Bandeirantes e BR‑101.
Otimização determinística (microrrede PV‑BESS‑rede)
main.py — problema de investimento e despacho em 24h (um cenário).
Modelo multi‑cenário com decisões compartilhadas
modelo_abstract_artigo_itens_322_323_4_5_6.py — decisões de investimento comuns e operação por cenário.
Sensibilidade / fronteira de viabilidade
analise_fronteira_viabilidade.py — varreduras paramétricas e gráficos interativos (HTML).
Extensões avançadas
advanced_features/feature_01_progressive_hedging.py (estocástico),
advanced_features/feature_08_robust_gamma.py (robusto Γ),
advanced_features/feature_10_benders.py (decomposição).
Seleção — modelagens que permitem análise conjunta de cenários rodoviários
Multi‑cenário com investimento compartilhado
modelo_abstract_artigo_itens_322_323_4_5_6.py

Conjunto de cenários SC com probabilidades prob_sc, decisões não‑antecipativas (comuns).
Objetivo técnico esperado:
min
;
w

Observação sobre TESTES - Gurobi chat/Figure_1.png
Não há referência a esse arquivo em nenhum script .py do repositório, então não é possível associá‑lo a um código gerador sem informação adicional.

Se quiser, eu consolido tudo em um arquivo de relatório no repositório (ex.: relatorio_modelagens_cenarios.md) com a mesma estrutura.