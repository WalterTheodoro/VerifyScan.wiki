# Qualidade

O que garante que o código faz o que diz: testes, cobertura, análise estática e o que o CI
confere a cada push.

[![CI](https://github.com/WalterTheodoro/VerifyScan/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/WalterTheodoro/VerifyScan/actions/workflows/ci.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=WalterTheodoro_VerifyScan&metric=alert_status)](https://sonarcloud.io/summary/overall?id=WalterTheodoro_VerifyScan)
[![Cobertura](https://sonarcloud.io/api/project_badges/measure?project=WalterTheodoro_VerifyScan&metric=coverage)](https://sonarcloud.io/summary/overall?id=WalterTheodoro_VerifyScan)

## Testes

Contagem de 29/11/2026:

| Onde | Testes | O que cobrem |
|---|---|---|
| Backend, sem banco | 1 054 | regras de risco, links, IA, print, cota, contas, logs, privacidade |
| Backend, com PostgreSQL de teste | 106 | o que só aparece contra um banco real: restrições, transações, migrações |
| Frontend | 200 | chamadas ao backend, telas, preparo da imagem, o que vai ao Sentry |
| Scripts do servidor | 89 | deploy com volta automática, backup, restauração, logs |

Regras que os testes seguem:

- **Teste não faz chamada de rede.** A IA, as bases de reputação e a Azure têm uma versão falsa
  e previsível nos testes. A única exceção são os testes de integração, que falam com um
  PostgreSQL de teste, nunca com o de produção.
- **Cada regra de privacidade tem teste.** Por exemplo: a imagem não toca o disco; o IP não
  aparece em log; a mensagem não vai para log, métrica nem Sentry; o link inteiro nunca volta
  na resposta.
- **Cada garantia sobre a IA tem teste.** Por exemplo: ela não consegue baixar o nível das
  regras; o que ela escreve chega à tela sem link, e-mail nem telefone; se ela falha, a análise
  sai assim mesmo.

## Cobertura

| Lado | Mínimo exigido | O que acontece abaixo dele |
|---|---|---|
| Backend | 75% | o CI reprova |
| Frontend | 25% das linhas | o CI reprova |

O número atual está no selo acima e no
[painel do SonarQube Cloud](https://sonarcloud.io/summary/overall?id=WalterTheodoro_VerifyScan).
Os dois mínimos são os que a disciplina pede. No frontend, as telas maiores ainda não têm teste
([ADR-0025](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0025-cobertura-de-testes.md)).

## Análise estática

- **No backend:** `ruff` (formato e erros comuns) e `mypy` (tipos).
- **No frontend:** `eslint` e o compilador do TypeScript.
- **SonarQube Cloud**, rodado pelo CI: bugs, vulnerabilidades, pontos de atenção de segurança e
  duplicação, em Python, TypeScript e nos workflows. Cada questão aceita sem correção está
  registrada com o motivo
  ([ADR-0027](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0027-analise-estatica.md)).
  O Quality Gate aparece no selo, mas ainda não bloqueia o merge.

## O que o CI confere

O workflow [`ci.yml`](https://github.com/WalterTheodoro/VerifyScan/blob/master/.github/workflows/ci.yml)
roda seis jobs a cada push:

| Job | O que faz |
|---|---|
| backend | `ruff`, `mypy`, todos os testes (com PostgreSQL) e a cobertura |
| frontend | `eslint`, TypeScript, testes e cobertura |
| cadeia de IP | sobe a pilha de produção inteira e confere que um cabeçalho forjado não muda a cota |
| Bicep | confere que a infraestrutura em código compila |
| scripts do servidor | `ruff`, `mypy` e os testes dos scripts de deploy e backup |
| sonar | envia o código e a cobertura para a análise estática |

Só depois do CI verde na `master` o deploy começa (ver [[Deploy]]).

## Medida da precisão

Além dos testes, as regras e a IA são medidas contra um conjunto de mensagens rotuladas, dividido
uma vez só em calibração e teste. Um comando calcula precisão e recall com intervalo de
confiança e grava um relatório datado. O CI reprova uma mudança que piore as regras na
calibração. Os relatórios estão em
[`docs/avaliacoes/`](https://github.com/WalterTheodoro/VerifyScan/tree/master/docs/avaliacoes), e
o resultado, em [[Requisitos]].

## O que falta

Não há teste de carga, nem teste automatizado de tela em navegador de verdade. As telas foram
conferidas à mão, em várias larguras, durante o desenvolvimento.
