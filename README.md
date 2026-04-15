# 📦 toolshop-quality-portfolio

> Hub central do portfolio de QA construído sobre o ecossistema **Practice Software Testing**.

[![QA Manual](https://img.shields.io/badge/QA%20Manual-2%20defeitos-red)](https://github.com/Wesleysc94/toolshop-manual-quality)
[![API Tests](https://img.shields.io/badge/API%20Tests-11%20aprovados-brightgreen)](https://github.com/Wesleysc94/toolshop-api-quality-suite)
[![E2E Tests](https://img.shields.io/badge/E2E%20Tests-5%20aprovados-brightgreen)](https://github.com/Wesleysc94/toolshop-web-e2e-playwright)

---

## Por que este portfolio existe

Em vez de criar projetos isolados, escolhi testar **um único produto em três camadas diferentes** — manual, API e E2E — para mostrar como cada frente se complementa num processo real de QA.

O produto escolhido foi o [Practice Software Testing](https://practicesoftwaretesting.com/), uma aplicação pública de e-commerce com API aberta.

---

## Visão geral dos resultados

```
┌─────────────────────────────────────────────────────────┐
│                   PRODUTO SOB TESTE                     │
│          practicesoftwaretesting.com                     │
├───────────────┬───────────────────┬─────────────────────┤
│  QA MANUAL    │  AUTOMAÇÃO API    │  AUTOMAÇÃO WEB E2E  │
│               │                   │                     │
│  • Escopo     │  • Catálogo       │  • Navegação        │
│  • Risco      │  • Autenticação   │  • Busca            │
│  • Smoke      │  • Carrinho       │  • Login/Logout     │
│  • Bugs       │  • Cenários neg.  │  • Checkout         │
│  • Release    │                   │  • Cenário negativo │
│               │                   │                     │
│  2 defeitos   │  11 testes ✅      │  5 testes ✅         │
│  No Go ❌     │  100% pass ✅      │  100% pass ✅        │
└───────────────┴───────────────────┴─────────────────────┘
```

---

## Repositórios do portfolio

### 📋 [toolshop-manual-quality](https://github.com/Wesleysc94/toolshop-manual-quality)

Etapa de QA manual. Contém:

- Definição de escopo funcional e análise de risco
- Plano de testes e checklist smoke
- Casos de teste organizados por área funcional
- **2 bug reports** com passos de reprodução, severidade e evidência
- Relatório de execução com reteste
- Recomendação final da rodada: **No Go**

**Por que isso importa:** Mostra capacidade de planejar uma rodada, executar com método, documentar falhas de forma clara e emitir parecer técnico independente.

### 🔌 [toolshop-api-quality-suite](https://github.com/Wesleysc94/toolshop-api-quality-suite)

Automação de API com **Python + pytest + httpx**. Contém:

- Testes de catálogo, autenticação, usuário autenticado e carrinho
- Cenários negativos básicos (respostas de erro esperadas)
- **11 testes aprovados** na rodada registrada

**Por que isso importa:** Mostra capacidade de automatizar validações na camada de serviço, que é onde a maioria dos bugs de integração aparece.

### 🌐 [toolshop-web-e2e-playwright](https://github.com/Wesleysc94/toolshop-web-e2e-playwright)

Automação web E2E com **Playwright + TypeScript**. Contém:

- Testes de navegação, busca, login/logout, erro de login e checkout
- Configuração Playwright com scripts de execução
- Relatório de execução com evidências
- **5 testes aprovados** (4 smoke + 1 negativo)

**Por que isso importa:** Mostra capacidade de automatizar fluxos críticos de usuário numa aplicação web real.

---

## Produto central

Todo o portfolio foi construído e executado sobre o mesmo produto:

| Recurso | URL |
|---|---|
| Aplicação web | https://practicesoftwaretesting.com/ |
| API principal | https://api.practicesoftwaretesting.com |
| Referência complementar | https://practiceautomatedtesting.com/api |

---

## Como revisar este portfolio

Se você é recrutador ou tech lead avaliando este trabalho, recomendo esta ordem:

| Passo | O que fazer | Tempo estimado |
|---|---|---|
| 1 | Leia o [RESUMO-DO-PORTFOLIO.txt](RESUMO-DO-PORTFOLIO.txt) | 2 min |
| 2 | Consulte o [guia de revisão](docs/guia-de-revisao.md) | 3 min |
| 3 | Veja o [mapa da qualidade](docs/mapa-da-qualidade.md) | 2 min |
| 4 | Abra o [manual-quality](https://github.com/Wesleysc94/toolshop-manual-quality) e leia os bug reports | 5 min |
| 5 | Confira os testes em [api-quality-suite](https://github.com/Wesleysc94/toolshop-api-quality-suite) | 5 min |
| 6 | Veja a suite E2E em [web-e2e-playwright](https://github.com/Wesleysc94/toolshop-web-e2e-playwright) | 5 min |

> ⏱️ **Revisão completa em ~22 minutos.**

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

## Roadmap

- [ ] Implementar Page Object Model na suite E2E
- [ ] Adicionar CI/CD com GitHub Actions
- [ ] Ampliar cobertura de testes de API (paginação, filtros)
- [ ] Segundo projeto de portfolio sobre produto diferente
- [ ] Testes de performance básicos

---

## Contato

**Wesley Carvalho** — Analista de QA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Wesley%20Carvalho-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wesley-carvalho94/)
[![Portfolio](https://img.shields.io/badge/WX%20Digital%20Studio-111?style=flat&logo=google-chrome&logoColor=white)](https://www.wxdigitalstudio.com.br)
