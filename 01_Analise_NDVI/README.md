# Monitoramento NDVI — Safra 25/26 (Power BI)

![Dashboard NDVI Safra 25/26](./dashboard_ndvi.png)

## 🎯 Objetivo
Acompanhar o vigor vegetativo (NDVI) e o status hídrico (NDWI) de uma operação agrícola **multi-município** na Safra 25/26, conectando indicadores executivos à priorização de talhões em campo.

## 📊 Principais Recursos e Indicadores
- **Filtros Dinâmicos:** Cultura, Status de Alerta e Município (permitindo análise isolada por cultura ou visão consolidada).
- **KPIs Executivos:** Área Monitorada (ha), NDVI Médio Atual, **Desvio vs. Histórico** e % de Talhões em Alerta.
- **Curva Fenológica:** Comparativo temporal por DAE (Dias Após a Emergência) entre o NDVI Atual e a Referência Histórica.
- **Tabela de Priorização:** Cruzamento de `Média de NDVI` e `Média de NDWI` com formatação condicional por `STATUS` (*Normal*, *Atenção* e *Crítico*) para direcionar visitas técnicas.

## 🧠 Decisões Técnicas e de Negócio
- **Integridade espectral:** Uso de **média** (e não soma) para NDVI e NDWI, preservando a escala normalizada dos índices (-1 a +1).
- **Desvio vs. Histórico:** Métrica criada para dar contexto temporal ao vigor atual (`NDVI Atual - NDVI Histórico Ref`), respondendo rapidamente se a lavoura está acima, em linha ou abaixo do esperado para a fase da safra.
- **Modelagem:** Estrutura em esquema estrela (*Star Schema*), separando dimensões (`d_Talhao`, `d_Calendario`), fato (`f_Monitoramento_NDVI`) e tabela dedicada para medidas DAX.
- **UI/UX (Dark Mode):** Paleta de alto contraste (`#0B132B` / `#1E293B`) com cores semânticas para leitura rápida em tela:
  - Normal / Soja: `#10B981`
  - Atenção / Milho: `#F59E0B`
  - Crítico: `#EF4444`
  - Neutro / Geral: `#38BDF8`

## 🛠️ Ferramentas Utilizadas
- Power BI Desktop
- DAX & Power Query
- Modelagem Dimensional (Star Schema)
