# Guia de Revisao

## Objetivo

Este repositorio serve como porta de entrada para o portfolio completo de QA.

O foco aqui e ajudar outra pessoa a entender:

- qual produto foi testado
- quais camadas de qualidade foram construidas
- quais resultados ja foram obtidos
- como validar cada etapa

## Ordem de leitura recomendada

1. Ler `RESUMO-DO-PORTFOLIO.txt`.
2. Ler o `README.md`.
3. Ler `docs/mapa-da-qualidade.md`.
4. Ler `docs/visao-geral-do-produto.md`.
5. Abrir os tres projetos complementares:
   - [toolshop-manual-quality](https://github.com/Wesleysc94/toolshop-manual-quality)
   - [toolshop-api-quality-suite](https://github.com/Wesleysc94/toolshop-api-quality-suite)
   - [toolshop-web-e2e-playwright](https://github.com/Wesleysc94/toolshop-web-e2e-playwright)

## Como validar cada camada

### QA manual

Abrir [toolshop-manual-quality](https://github.com/Wesleysc94/toolshop-manual-quality) e revisar:

- relatorios de execucao
- bug reports
- recomendacao final da rodada

### API

Abrir [toolshop-api-quality-suite](https://github.com/Wesleysc94/toolshop-api-quality-suite) e revisar:

- testes em `tests/`
- relatorio de execucao
- evidencias da rodada

### Web

Abrir [toolshop-web-e2e-playwright](https://github.com/Wesleysc94/toolshop-web-e2e-playwright) e revisar:

- testes em `tests/`
- relatorio de execucao
- screenshots e saidas da rodada

## Resumo atual

Na primeira fase do portfolio:

- a camada manual registrou 2 defeitos relevantes
- a camada de API aprovou 11 testes
- a camada web aprovou 5 testes
