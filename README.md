# 📦 toolshop-quality-portfolio

> Hub do **Case Study 1** do portfolio de QA, construído sobre o ecossistema **Practice Software Testing**.

**English summary:** This repository is the hub for Case Study 1, where one public product is analyzed through manual QA, API automation, and web E2E automation.

[![QA Manual](https://img.shields.io/badge/QA%20Manual-2%20defeitos-red)](https://github.com/Wesleysc94/toolshop-manual-quality)
[![API Tests](https://img.shields.io/badge/API%20Tests-11%20aprovados-brightgreen)](https://github.com/Wesleysc94/toolshop-api-quality-suite)
[![E2E Tests](https://img.shields.io/badge/E2E%20Tests-5%20aprovados-brightgreen)](https://github.com/Wesleysc94/toolshop-web-e2e-playwright)

🔎 **Portfolio principal:** [Wesleysc94](https://github.com/Wesleysc94/Wesleysc94)
🧪 **Outro estudo de caso:** [swaglab-quality-suite](https://github.com/Wesleysc94/swaglab-quality-suite)

---

## Objetivo

Organizar o primeiro estudo de caso do portfolio de QA em uma narrativa única, registrando como um único produto público foi analisado em três camadas complementares:

- QA manual
- automação de API
- automação web E2E

Este repositório funciona como ponto de entrada do case: ele explica o contexto, conecta os três repositórios de apoio e orienta a revisão.

---

## Produto sob teste

Todo o estudo de caso foi construído sobre o mesmo produto:

| Recurso | URL |
|---|---|
| Aplicação web | https://practicesoftwaretesting.com/ |
| API principal | https://api.practicesoftwaretesting.com |
| Referência complementar | https://practiceautomatedtesting.com/api |

---

## Visão geral dos resultados

```
┌─────────────────────────────────────────────────────────┐
│                   CASE STUDY 1                         │
│         Practice Software Testing em 3 camadas         │
├───────────────┬───────────────────┬─────────────────────┤
│  QA MANUAL    │  AUTOMAÇÃO API    │  AUTOMAÇÃO WEB E2E  │
│               │                   │                     │
│  • Escopo     │  • Catálogo       │  • Navegação        │
│  • Risco      │  • Autenticação   │  • Busca            │
│  • Smoke      │  • Carrinho       │  • Login/Logout     │
│  • Bugs       │  • Cenários neg.  │  • Checkout         │
│  • Release    │                   │  • Cenário negativo │
│               │                   │                     │
│  2 defeitos   │  11 testes ✅     │  5 testes ✅       │
│  No Go ❌     │  100% pass ✅     │  100% pass ✅      │
└───────────────┴───────────────────┴─────────────────────┘
```

---

## Repositórios do estudo de caso

### 📋 [toolshop-manual-quality](https://github.com/Wesleysc94/toolshop-manual-quality)

Etapa de QA manual. Contém:

- definição de escopo e análise de risco
- plano de testes e checklist smoke
- casos de teste por área funcional
- **2 bug reports** com passos de reprodução e evidências
- recomendação final da rodada: **No Go**

### 🔌 [toolshop-api-quality-suite](https://github.com/Wesleysc94/toolshop-api-quality-suite)

Automação de API com **Python + pytest + httpx**. Contém:

- testes de catálogo, autenticação, usuário autenticado e carrinho
- cenários negativos básicos
- **11 testes aprovados** na rodada registrada

### 🌐 [toolshop-web-e2e-playwright](https://github.com/Wesleysc94/toolshop-web-e2e-playwright)

Automação web E2E com **Playwright + TypeScript**. Contém:

- testes de navegação, busca, login/logout, erro de login e checkout
- scripts de execução e relatório HTML
- **5 testes aprovados** na rodada registrada

---

## Como revisar este estudo de caso

| Passo | O que fazer | Tempo estimado |
|---|---|---|
| 1 | Leia o [RESUMO-DO-PORTFOLIO.txt](RESUMO-DO-PORTFOLIO.txt) | 2 min |
| 2 | Consulte o [guia de revisão](docs/guia-de-revisao.md) | 3 min |
| 3 | Veja o [mapa da qualidade](docs/mapa-da-qualidade.md) | 2 min |
| 4 | Abra o [toolshop-manual-quality](https://github.com/Wesleysc94/toolshop-manual-quality) | 5 min |
| 5 | Confira o [toolshop-api-quality-suite](https://github.com/Wesleysc94/toolshop-api-quality-suite) | 5 min |
| 6 | Veja a suíte do [toolshop-web-e2e-playwright](https://github.com/Wesleysc94/toolshop-web-e2e-playwright) | 5 min |

> ⏱️ Revisão completa em ~22 minutos.

---

## Estrutura deste repositório

```
toolshop-quality-portfolio/
├── README.md                    ← Você está aqui
├── RESUMO-DO-PORTFOLIO.txt      ← Leitura rápida (2 min)
├── 00-LEIA-PRIMEIRO.txt         ← Orientação inicial
├── docs/
│   ├── visao-geral-do-produto.md
│   ├── mapa-da-qualidade.md
│   ├── guia-de-revisao.md
│   └── roadmap.md
└── evidence/
    └── README.md                ← Índice das evidências
```

---

## O que este estudo de caso entrega

- **Cobertura em três camadas** — manual, API e E2E sobre o mesmo produto
- **Leitura orientada por risco** — escopo, priorização e recomendação final
- **Documentação auditável** — evidências, relatórios e ordem de revisão definida
- **Automação prática** — API em Python/pytest e web em Playwright/TypeScript
- **Conexão entre resultados** — os três repositórios se complementam sem sobreposição

---

## Contato

**Wesley Carvalho** — Analista de QA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Wesley%20Carvalho-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wesley-carvalho94/)
[![Portfolio](https://img.shields.io/badge/WX%20Digital%20Studio-111?style=flat&logo=google-chrome&logoColor=white)](https://www.wxdigitalstudio.com.br)
