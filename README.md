# 📊 Análise de Dados — Steam Store Games (Power BI)

Projeto de Business Intelligence desenvolvido no **Power BI** com o objetivo de analisar o mercado de jogos da Steam, apoiando decisões de publicação e investimento com base em volume de lançamentos, precificação, suporte a plataformas e taxa de aprovação dos jogadores.

---

## 🎯 Principais Indicadores (KPIs)

- **Total de Jogos Analisados:** ~27 mil títulos
- **Taxa de Aprovação Média:** 81,22%
- **Jogos Gratuitos (Free-to-Play):** 44,61% do catálogo

---

## 🖥️ Estrutura do Dashboard

### 1. Visão Geral
Apresenta os principais KPIs do catálogo, distribuição por perfil de plataforma, evolução de lançamentos ao longo dos anos e segmentação temporal por ano.

![Visão Geral](imagens/visao_geral.png)

### 2. Preço e Mercado
Compara o volume de jogos e a taxa de aprovação por faixa de preço, além de trazer uma tabela detalhada de títulos com filtro interativo por plataforma (`Apenas Windows` vs. `Multiplataforma`).

![Preço e Mercado](imagens/preco_mercado.png)

---

## 🛠️ Arquitetura e Recursos Técnicos

- **Modelagem de Dados:** Esquema Estrela (*Star Schema*) conectando a tabela fato `steam` à tabela dimensão `d_calendario`.
- **Medidas DAX:** Tabela dedicada `_Medidas` com 13 métricas criadas (incluindo `Total Jogos`, `Taxa Aprovacao`, `Preco Medio` e `% Jogos Gratuitos`).
- **Segurança em Nível de Linha (RLS):** Perfis configurados e validados para **Apenas Windows** e **Multiplataforma**.

---

## 📁 Arquivos do Repositório

- `analise_steam.pbix` — Projeto completo no Power BI Desktop.
- `analise_steam.pdf` — Versão estática do relatório exportada em PDF.
- `steam.csv` — Base de dados utilizada na análise.
- `imagens/` — Capturas de tela das páginas do dashboard.
