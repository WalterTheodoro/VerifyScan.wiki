# VerifyScan

[![CI](https://github.com/WalterTheodoro/VerifyScan/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/WalterTheodoro/VerifyScan/actions/workflows/ci.yml)
[![Deploy](https://github.com/WalterTheodoro/VerifyScan/actions/workflows/deploy.yml/badge.svg)](https://github.com/WalterTheodoro/VerifyScan/actions/workflows/deploy.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=WalterTheodoro_VerifyScan&metric=alert_status)](https://sonarcloud.io/summary/overall?id=WalterTheodoro_VerifyScan)
[![Cobertura](https://sonarcloud.io/api/project_badges/measure?project=WalterTheodoro_VerifyScan&metric=coverage)](https://sonarcloud.io/summary/overall?id=WalterTheodoro_VerifyScan)

**"Isso é golpe?"** O VerifyScan recebe uma mensagem suspeita (texto, link, print ou e-mail
colado) e devolve o **nível de risco** (baixo, médio ou alto), **os motivos** e **o que fazer**,
em português simples, para quem tem pouca familiaridade com tecnologia.

- **Site:** <https://verifyscan.chilecentral.cloudapp.azure.com>
- **Código:** <https://github.com/WalterTheodoro/VerifyScan>
- **O que é:** trabalho de conclusão de curso de Engenharia de Software (Católica SC), de
  Walter Theodoro Butenes Alves.

## Como funciona, em quatro linhas

1. A pessoa cola a mensagem ou envia o print. Não precisa de conta.
2. Regras próprias procuram sinais de golpe no texto e no endereço dos links. O link nunca é
   aberto.
3. Uma IA lê a mensagem e escreve a explicação. Ela pode subir o nível de risco que as regras
   deram, e nunca baixar.
4. A tela mostra o nível, os motivos e os próximos passos. Sem a IA, o resultado sai só das
   regras.

## Índice

| Página | O que tem |
|---|---|
| [Requisitos](Requisitos) | os 23 requisitos do projeto, a situação de cada um e a prova |
| [User stories](User-Stories) | as 18 histórias de usuário, com critérios de aceitação e testes |
| [Fluxos de negócio](Fluxos-de-Negocio) | os três fluxos: texto e link, print, conta e histórico |
| [Arquitetura](Arquitetura) | diagramas C4: contexto, contêineres e implantação na Azure |
| [Deploy](Deploy) | como uma versão vai para o ar, backup, restauração e logs |
| [Observabilidade](Observabilidade) | logs, métricas e erros, e o que nunca sai neles |
| [Qualidade](Qualidade) | testes, cobertura, análise estática e o que o CI confere |
| [Decisões](Decisoes) | o índice dos 29 registros de decisão de arquitetura (ADRs) |

## Documentos no repositório

- [RFC v1.1](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/RFC-VerifyScan-v1.1.pdf),
  a especificação inicial, e a
  [errata](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/errata-rfc-v1.1.md),
  com os 28 pontos em que o que foi construído difere dela e o porquê de cada um.
- [Diário de bordo](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/diario.md):
  o que foi feito em cada sessão, incluindo o que deu errado.
- [Relatórios de avaliação](https://github.com/WalterTheodoro/VerifyScan/tree/master/docs/avaliacoes):
  precisão e recall medidos contra o conjunto de mensagens rotuladas.

## O que não foi feito

Dito aqui para não ser descoberto depois: não há teste de carga (100 usuários simultâneos), não
há monitor que meça a disponibilidade, não houve pesquisa de satisfação, o cabeçalho de e-mail
não é analisado e a precisão foi medida com mensagens sintéticas, não reais. O detalhe está em
[Requisitos](Requisitos).
