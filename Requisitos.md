# Requisitos

O resumo da situação de cada requisito do RFC. A matriz completa, com o arquivo, o teste ou o
ADR que prova cada linha, está em
[`docs/requisitos.md`](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/requisitos.md).

**Situações:** *atendido* (como o RFC descreve, com teste) · *com desvio* (feito de outro jeito;
a [errata](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/errata-rfc-v1.1.md)
diz o que mudou e por quê) · *parcial* · *não medido*.

## Funcionais

| ID | Requisito | Situação |
|---|---|---|
| RF01 | Inserir texto livre | atendido |
| RF02 | Enviar um link | atendido |
| RF03 | Enviar um print | atendido |
| RF04 | Extrair o texto do print | com desvio: lido por IA com visão, não por OCR (errata 19) |
| RF05 | Extrair os links do texto e do print | atendido |
| RF06 | Verificar links em bases de phishing | com desvio: só o domínio é consultado (errata 15) |
| RF07 | Analisar padrões no texto | com desvio: sete categorias, cada uma conta uma vez (errata 23) |
| RF08 | Reputação de domínios (VirusTotal, Google Safe Browsing) | com desvio: o mesmo do RF06 |
| RF09 | Nível de risco: baixo, médio ou alto | atendido |
| RF10 | Explicação em linguagem simples, por IA | com desvio: a IA lê a mensagem (errata 13) |
| RF11 | Criar conta e entrar | atendido |
| RF12 | Histórico de quem tem conta | com desvio: 7 dias, com aviso (errata 12) |
| RF13 | A IA nunca recebe o conteúdo bruto | com desvio: recebe como dado e só pode subir o nível (errata 13) |
| RF14 | Colar um e-mail | **parcial**: analisado como texto; cabeçalho e remetente fora (errata 1) |

## Não funcionais

| ID | Requisito | Situação |
|---|---|---|
| RNF01 | Resposta em menos de 30 s | atendido: pior caso de ≈ 20 s no texto e ≈ 27 s no print |
| RNF02 | 100 usuários simultâneos | **não medido**: não há teste de carga |
| RNF03 | Autenticação segura | com desvio: Argon2id e sessão em banco (errata 9 e 10) |
| RNF04 | HTTPS | com desvio: HTTPS até o proxy; dentro do servidor, rede interna (errata 27) |
| RNF05 | Uso no celular | atendido, conferido à mão em sete larguras de tela |
| RNF06 | Imagem não é guardada | atendido |
| RNF07 | Disponível 95% do tempo | **não medido**: não há monitor externo |
| RNF08 | Funcionar sem a IA | com desvio: vale para o texto; o print responde 503 com frase clara (errata 20) |
| RNF09 | Funcionar sem as bases de reputação | atendido |

## Em números

| | Atendido | Com desvio | Parcial | Não medido |
|---|---|---|---|---|
| Funcionais (14) | 6 | 7 | 1 | 0 |
| Não funcionais (9) | 4 | 3 | 0 | 2 |

**Precisão (KPI do RFC):** na divisão de teste do conjunto rotulado, regras e IA juntas tiveram
precisão de 93,3% e recall de 100% (52 mensagens sintéticas). Não é medida com mensagens reais.
As regras de negócio e os demais KPIs estão na
[matriz completa](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/requisitos.md).

Ver também: [[User stories|User-Stories]] · [[Fluxos de negócio|Fluxos-de-Negocio]]
