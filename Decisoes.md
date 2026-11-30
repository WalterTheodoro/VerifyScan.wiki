# Decisões

Toda escolha não óbvia do projeto virou um registro de decisão de arquitetura (ADR): o contexto,
as opções consideradas, a decisão e as consequências. São 29. Cada linha abaixo diz o que foi
decidido e leva ao arquivo no repositório.

A pasta: [`docs/adr/`](https://github.com/WalterTheodoro/VerifyScan/tree/master/docs/adr).

## Base do projeto

| ADR | Decisão |
|---|---|
| [0001](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0001-stack-e-ferramentas.md) | A stack: Next.js no frontend, FastAPI com SQLAlchemy assíncrono no backend, PostgreSQL |
| [0002](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0002-orcamento-de-tempo-do-pipeline.md) | Cada etapa da análise tem um tempo limite, e a soma cabe nos 30 segundos |
| [0003](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0003-degradacao-sem-apis-externas.md) | Serviço de fora que falha não derruba a análise: a resposta sai e avisa o que faltou |
| [0007](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0007-event-loop-do-windows.md) | Como rodar o banco assíncrono no Windows, ambiente de desenvolvimento |

## Regras de risco e avaliação

| ADR | Decisão |
|---|---|
| [0004](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0004-motor-de-risco.md) | Cada categoria de sinal pontua uma vez, para o tamanho do texto não virar risco |
| [0005](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0005-metodologia-de-avaliacao.md) | Na medição, risco médio conta como golpe: deixar passar um golpe custa mais |
| [0008](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0008-contrato-do-regras-yaml.md) | Pesos e padrões ficam num arquivo versionado, validado quando o sistema sobe |
| [0009](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0009-forma-canonica-de-url.md) | Como um link é encontrado no texto e posto numa forma única |
| [0021](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0021-corpus-sintetico-divisao-e-metricas.md) | Mensagens de teste sintéticas, divididas uma vez só em calibração e teste |
| [0022](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0022-links-e-dominios-sem-abrir-o-link.md) | O link é analisado só pelo endereço; o sistema nunca o abre |
| [0028](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0028-reputacao-de-links.md) | Reputação pelo Google Safe Browsing e pelo VirusTotal, enviando só o domínio |

## Inteligência artificial

| ADR | Decisão |
|---|---|
| [0020](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0020-analise-com-ia.md) | A IA lê a mensagem como dado, sugere um nível e só pode subir o das regras |
| [0023](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0023-analise-de-print.md) | O print é lido por IA com visão, e o texto lido segue o mesmo caminho do texto colado |
| [0024](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0024-limites-de-uso-teto-de-gasto-e-protecao-do-login.md) | Cota diária de IA, teto de gasto e proteção do login, sem nunca gravar o IP |

## Dados, conta e privacidade

| ADR | Decisão |
|---|---|
| [0006](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0006-privacidade-e-dados.md) | Análise sem conta não guarda o texto; o que é guardado, de quem e por quanto tempo |
| [0011](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0011-postgres-gerenciado-neon.md) | O banco gerenciado da primeira hospedagem (substituído pelo ADR-0029) |
| [0012](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0012-esquema-inicial-e-persistencia-anonima.md) | O esquema do banco, o registro da análise e os testes contra um PostgreSQL real |
| [0013](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0013-autenticacao-argon2id-sessao-opaca.md) | Senha com Argon2id e sessão guardada no banco, num cookie que o JavaScript não lê |
| [0015](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0015-historico-sete-dias-sem-texto.md) | O histórico dura 7 dias; depois, a análise deixa de ser da conta |
| [0018](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0018-texto-no-historico-para-quem-tem-conta.md) | A mensagem fica no histórico de quem tem conta, pelos 7 dias, com aviso |
| [0019](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0019-trocar-senha-excluir-conta-e-faxina-de-sessoes.md) | Trocar a senha e excluir a conta pela tela; limpeza das sessões vencidas |

## Interface

| ADR | Decisão |
|---|---|
| [0010](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0010-interface-acessibilidade-e-progresso.md) | O nível de risco nunca é dito só por cor: sempre cor, ícone e palavra |
| [0014](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0014-proxy-same-origin-pelo-next.md) | O navegador fala só com o frontend, que repassa as chamadas ao backend |
| [0016](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0016-area-da-conta-com-rotas-aninhadas.md) | A área da conta tem um endereço para cada parte: histórico, dados e privacidade |
| [0017](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0017-espera-pelo-backend.md) | O que a tela faz enquanto o backend não responde (da época em que ele dormia) |

## Qualidade e operação

| ADR | Decisão |
|---|---|
| [0025](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0025-cobertura-de-testes.md) | Cobertura de testes medida nos dois lados, com um mínimo que reprova o CI |
| [0026](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0026-observabilidade.md) | Logs estruturados, métricas e Sentry, levando só metadado |
| [0027](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0027-analise-estatica.md) | Análise estática com o SonarQube Cloud, rodada pelo CI |
| [0029](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0029-hospedagem-na-azure.md) | Hospedagem numa máquina virtual da Azure, com deploy automático e sem SSH |

## Onde o que foi construído difere do RFC

Os desvios em relação à especificação inicial estão reunidos, com o porquê de cada um, na
[errata](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/errata-rfc-v1.1.md).

Ver também: [[Arquitetura]] · [[Requisitos]]
