# Observabilidade

Como se vê o que o VerifyScan está fazendo: logs, métricas e erros. Esta página é o resumo; os
campos, os eventos, as métricas e as variáveis estão em
[`docs/observabilidade.md`](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/observabilidade.md).

## A regra que vale para os três

**Só sai metadado:** tipo, nível, duração, status, motivo. Nunca saem o texto da mensagem, o
print, o link analisado, o e-mail, a senha, o IP de quem usou, o identificador da conta, cookie
ou segredo. De um erro saem o tipo e a pilha, nunca a mensagem dele, que pode citar o que a
pessoa mandou. Há teste automatizado com conteúdo marcado para cada saída.

## As três peças

| Peça | O que é | Para que serve |
|---|---|---|
| **Logs** | uma linha JSON por acontecimento, com o identificador da requisição | seguir uma requisição do começo ao fim |
| **Métricas** | contadores e tempos no formato do Prometheus, em `/metrics`, com token | saber quantas análises, de que nível, quanto demoram e quantas ficaram sem IA |
| **Erros** | Sentry, no backend e no frontend | ser avisado de um erro e ver onde aconteceu |

## Seguir uma requisição

Toda resposta do backend traz o cabeçalho `X-Request-ID`. Todas as linhas de log daquela
requisição repetem o mesmo valor, e o erro no Sentry também. Com esse valor em mãos, o comando
de logs do servidor mostra só as linhas dela (ver [[Deploy]]).

## O que cada acontecimento registra

Alguns exemplos: `analise_concluida` (tipo, nível das regras, nível final, se a IA foi usada,
duração), `ia_falhou` (motivo), `cota_excedida`, `login_falhou` (motivo, nunca o e-mail),
`reputacao_indisponivel` (qual base, motivo, nunca o domínio). A lista completa está no guia.

## Limites conhecidos

- **As métricas não são alcançáveis de fora em produção:** o backend não é público. Elas são
  lidas de dentro do servidor, a pedido e resumidas, sem que o token saia do backend.
- **Os contadores ficam na memória do processo** e zeram a cada deploy. O gasto com a IA, que
  precisa ser exato, fica no banco.
- **Não há painel** nem monitor externo de disponibilidade.

A decisão:
[ADR-0026](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0026-observabilidade.md).
Ver também: [[Qualidade]].
