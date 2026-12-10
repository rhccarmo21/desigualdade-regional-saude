# Regional Health Inequality

## Project overview

Regional disparities in Brazilian health access.

## Research or development question

How uneven is access to health services?

## Objectives and proposed methodology

Compare SUS and DATASUS indicators with population denominators and regional coverage checks.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# 📊 Desigualdade Regional em Saúde

Estudo de disparidades no acesso à saúde entre regiões brasileiras com dados do SUS e DATASUS.

---

## 🎯 Objetivo

Este projeto busca analisar as desigualdades regionais no acesso aos serviços de saúde no Brasil. Por meio da exploração de dados, pretende-se:

- Identificar disparidades entre regiões e municípios;
- Avaliar a cobertura e qualidade dos serviços de saúde;
- Apoiar políticas públicas para redução das desigualdades.

---

## 🧰 Tecnologias e Ferramentas

- Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly)  
- Jupyter Notebooks  
- Git e GitHub  
- Dados abertos do SUS e DATASUS  

---

## 📁 Estrutura do Projeto

desigualdade-regional-saude/
├── data/ # Dados brutos e processados

├── notebooks/ # Jupyter Notebooks com análises

├── src/ # Scripts auxiliares e funções

├── preprocessing/ # Pré-processamento e limpeza de dados

├── outputs/ # Gráficos, tabelas e resultados

├── analise/ # Relatórios e interpretações

├── docs/ # Documentação complementar

├── tests/ # Testes do código

├── README.md # Este arquivo

├── requirements.txt # Dependências do projeto

├── .gitignore # Arquivos a serem ignorados pelo Git

└── LICENSE # Licença do projeto


---

## 📊 Fontes de Dados

- SUS – Sistema Único de Saúde  
- DATASUS – Departamento de Informática do SUS  
- Dados Abertos do Governo Federal  

---

## 🔍 Possíveis Perguntas de Pesquisa

- Quais regiões apresentam maior dificuldade de acesso aos serviços de saúde?  
- Existe correlação entre indicadores socioeconômicos e a cobertura de saúde?  
- Como evoluiu o acesso à saúde pública nos últimos anos nas diferentes regiões?  

---

## 📌 Status do Projeto

🟢 Em desenvolvimento

---

## 📄 Licença

Este projeto está licenciado sob os termos da MIT License.
