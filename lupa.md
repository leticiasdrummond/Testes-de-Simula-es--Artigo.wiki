Claro, Letícia — reorganizei tudo em um **texto limpo, estruturado e coerente**, mantendo seu conteúdo técnico, mas agora com narrativa fluida e seções bem definidas. Assim você pode colar direto na Wiki ou usar como base para um relatório.

---

# Levantamento das Modelagens no Repositório

Alguns resultados gráficos estão espalhados em subpastas, então aqui vai um **mapeamento completo das modelagens**, seguido da **seleção das que permitem análise conjunta de cenários rodoviários** e, por fim, a **descrição gráfica das imagens com suas formulações matemáticas**.

---

## 1. Modelagens Presentes no Repositório

### **1.1 Simulação de filas e demanda VE (determinística/estocástica)**  
**Arquivo:** `simulacao_eletroposto_ve.py`  
Gera perfis de chegada, filas, potência instantânea, tempos de espera e métricas operacionais.

---

### **1.2 Análise de cenários rodoviários (corredores)**  
**Arquivo:** `analise_secao_3_2_rodovia.py`  
Aplica a simulação aos corredores:  
- Via Dutra  
- Anhanguera–Bandeirantes  
- BR‑101  

---

### **1.3 Otimização determinística (microrrede PV‑BESS‑rede)**  
**Arquivo:** `main.py`  
Problema de investimento e despacho em 24h com **um único cenário**.

---

### **1.4 Modelo multi‑cenário com decisões compartilhadas**  
**Arquivo:** `modelo_abstract_artigo_itens_322_323_4_5_6.py`  
Modelo de investimento com decisões não‑antecipativas e operação por cenário.

---

### **1.5 Sensibilidade / fronteira de viabilidade**  
**Arquivo:** `analise_fronteira_viabilidade.py`  
Varreduras paramétricas, gráficos interativos e análises de viabilidade.

---

### **1.6 Extensões avançadas**  
Local: `advanced_features/`

- `feature_01_progressive_hedging.py` — programação estocástica (PH)  
- `feature_08_robust_gamma.py` — otimização robusta com orçamento \(\Gamma\)  
- `feature_10_benders.py` — decomposição de Benders  

---

# 2. Seleção — Modelagens que Permitem Análise Conjunta de Cenários Rodoviários

Entre todas as modelagens, **apenas três** permitem combinar múltiplos cenários no mesmo modelo, com decisões conjuntas:

### **2.1 Modelo multi‑cenário com investimento compartilhado**  
Arquivo: `modelo_abstract_artigo_itens_322_323_4_5_6.py`

- Conjunto de cenários \(SC\)  
- Probabilidades \(prob\_sc\)  
- Decisões não‑antecipativas (comuns a todos os cenários)  
- Operação específica por cenário  

Objetivo técnico (forma genérica):

\[
\min \sum_{sc \in SC} prob_{sc} \cdot f_{sc}(x, y_{sc})
\]

---

### **2.2 Programação estocástica — Progressive Hedging**  
Arquivo: `advanced_features/feature_01_progressive_hedging.py`

Dois estágios com não‑antecipação explícita:

\[
x_s = \bar{x},\;\forall s
\]

Subproblema por cenário:

\[
\min f_s(x_s, y_s) + w_s^\top x_s + \frac{\rho}{2}\lVert x_s - \bar{x} \rVert^2
\]

Atualização:

\[
w_s^{k+1} = w_s^k + \rho(x_s^k - \bar{x}^k)
\]

---

### **2.3 Otimização robusta com orçamento \(\Gamma\)**  
Arquivo: `advanced_features/feature_08_robust_gamma.py`

Parâmetros incertos (irradiância, carga) dentro de intervalos.

Reformulação robusta:

\[
\sum_i \hat{a}_i x_i + \Gamma z + \sum_i p_i \le b
\]

\[
p_i + z \ge \bar{a}_i x_i
\]

Essas três modelagens são as **únicas** que realmente combinam cenários no mesmo modelo.

---

# 3. Observação sobre TESTES — `Gurobi chat/Figure_1.png`

Esse arquivo **não aparece referenciado em nenhum script** do repositório.  
Sem informação adicional, não é possível associá‑lo a um código gerador.

---

Se quiser, posso transformar tudo isso em um **relatório final** (`relatorio_modelagens_cenarios.md`) já formatado com sumário, links internos e seções prontas para a Wiki.