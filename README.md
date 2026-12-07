# 📊 Panorama de Experiência e NPS — PUCPR / Grupo Marista (2021–2026)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query%20(M)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data UX](https://img.shields.io/badge/Data%20UX%20%26%20Governance-800020?style=for-the-badge)

> **Projeto de Business Intelligence, Engenharia de Dados e Data UX** concebido para transformar registros brutos de pesquisas institucionais e feedbacks abertos em inteligência acionável para a diretoria acadêmica e administrativa.

---

## 🖼️ Visão Geral do Painel Executivo

*(Nota: Salve os prints do seu dashboard na pasta `imagens/` com os nomes abaixo para que apareçam automaticamente aqui)*

### Tela 1 — Visão Quantitativa (Monitoramento Histórico e Zonas de Qualidade)
![Visão Quantitativa](imagens/tela1-quantitativa.png)

### Tela 2 — Visão Qualitativa (Diagnóstico de Causas Raízes em 4 Quadrantes)
![Visão Qualitativa](imagens/tela2-qualitativa.png)

---

## 🎯 Premissa Metodológica e Governança

Toda a engenharia de dados deste projeto seguiu o princípio rigoroso de **Transparência Analítica**: nunca ocultar registros nulos, vazios ou inconsistentes sem diagnosticar sua causa raiz. Em vez de filtros visuais superficiais que escondem anomalias, cada exceção foi auditada, tratada na camada de ETL ou explicitada nos indicadores para garantir **100% de integridade amostral**.

---

## 🛠️ Arquitetura Técnica & Engenharia de Dados

### 1. Tratamento e Saneamento (ETL / Power Query)
* **Auditoria da Fato (`tbBaseNPS`):** Padronização das dimensões categóricas (`Curso_Tratado`, `Campus_Tratado`, `Periodo_Tratado`) e criação de regra defensiva na classificação NPS: **13 ocorrências** com pontuação fora da escala oficial (`0 a 10`) foram rotuladas explicitamente como **`Inválida`**, evitando distorções no cálculo líquido.
* **Taxonomia Qualitativa Automatizada (`tbComentarios`):** Implementação de árvore de decisão textual sobre **1.000 relatos abertos**, segregando **898 comentários qualitativos úteis** de **102 registros não avaliativos/vazios**, além de isolar experiências ambivalentes (`Misto: Elogio + Ponto de Melhoria`) e classificar em pilares institucionais (*Docentes, Aulas e Avaliação*, *Coordenação e Grade Horária*, *Infraestrutura*, *Atendimento Financeiro*, etc.).

### 2. Modelagem Relacional (Star Schema)
* **Correção de Integridade Referencial:** Substituição do relacionamento `1:1` bidirecional (que gerava registros órfãos exibidos como `"(Em branco)"`) por um relacionamento **Muitos para Um (`*:1`)** de `tbComentarios` para `tbBaseNPS` via `ID_resposta` com **direção de filtro único**.

### 3. Métricas Blindadas (DAX)
* Isolamento de contexto entre tabelas quantitativas e qualitativas para evitar sobreposição de contagens:
```dax
Volume_Comentarios = COUNTA(tbComentarios[ID_comentario])
```
* Medidas de cálculo de NPS (`% Promotores - % Detratores`) blindadas contra notas fora do intervalo oficial.

---

## 📈 Principais Achados e Diagnóstico Estratégico (2021–2026)

* **Trajetória de Recuperação:** Superação do vale histórico crítico de **2021** (faixa de `-48,6` pontos) com estabilização consistente entre **`-13,0` e `-14,5` pontos** nos ciclos de 2022–2026.
* **Anatomia da Insatisfação:** Entre os 1.000 relatos auditados, **51,6% (516)** são de Detratores, confirmando que o comentário espontâneo atua majoritariamente como canal de manifestação de dor.
* **Principais Ofensores:** O eixo acadêmico lidera os atritos (*Docentes, Aulas e Avaliação* com 137 menções / 75 detratores; *Coordenação e Grade Horária* com 105 menções / 63 detratores), seguido por gargalos pontuais em *Infraestrutura* e *Atendimento Financeiro*.
* **Oportunidade de Conversão Rápida:** Identificação de **214 Passivos** e **169 relatos Mistos** — estudantes que reconhecem o valor da instituição, mas tiveram a nota reduzida por falhas operacionais específicas.

---

## 📚 Documentação Executiva Completa (PDFs)

Para uma leitura aprofundada das regras de negócio, matriz de rastreabilidade e recomendações à diretoria, acesse os documentos técnicos na pasta `docs/`:

* 📄 **[1. Documentação Executiva — Arquitetura, Governança e Design](docs/1%20-%20Documentação%20Executiva%20-%20Panorama%20de%20Experiência%20e%20NPS%20(2021-2026).pdf)**
* 📋 **[2. Guia de Respostas Rápidas — Matriz Enunciado vs. Solução](docs/2%20-%20Guia%20de%20Respostas%20Rápidas%20-%20Enunciado%20vs.%20Solução%20(Grupo%20Marista).pdf)**
* 📊 **[3. Diagnóstico Executivo e Análise Estratégica de NPS (PUCPR)](docs/3%20-%20Diagnóstico%20Executivo%20e%20Análise%20Estratégica%20de%20NPS%20-%20PUCPR%20(2021-2026).pdf)**

---

## 📁 Estrutura do Repositório

```text
├── case_nps_puc.pbip             # Arquivo principal de abertura do projeto (Power BI Project)
├── case_nps_puc.Report/          # Definições visuais, páginas, temas e layout (Data UX)
├── case_nps_puc.SemanticModel/   # Modelo dimensional, relacionamentos e medidas DAX
├── docs/                         # Documentação executiva, matriz de rastreabilidade e diagnósticos (PDF)
├── imagens/                      # Capturas de tela das páginas do dashboard
└── README.md                     # Apresentação executiva do projeto
```