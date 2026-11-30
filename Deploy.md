# Deploy

Como o VerifyScan vai para o ar e como é mantido. Esta página é o resumo; os comandos, as
tabelas de segredos e os problemas comuns estão no guia completo,
[`docs/deploy.md`](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/deploy.md).

| O quê | Onde |
|---|---|
| Endereço | <https://verifyscan.chilecentral.cloudapp.azure.com> |
| Servidor | uma máquina virtual na Azure, região do Chile, com Docker Compose |
| Imagens | registro do GitHub (GHCR), uma por commit |
| Segredos | cofre da Azure (Key Vault) |
| Backups | armazenamento da Azure (Blob Storage), por 7 dias |
| Infraestrutura | descrita em código, em [`infra/`](https://github.com/WalterTheodoro/VerifyScan/tree/master/infra) |

## Como uma versão vai para o ar

Sozinha. Ninguém entra no servidor: ele não tem SSH.

1. Um push na `master` roda o CI (testes, análise estática, compilação da infraestrutura).
2. Se o CI passa, o workflow de deploy constrói as duas imagens e as publica com o identificador
   do commit.
3. O workflow manda o servidor publicar aquele commit, pelo *run-command* da Azure.
4. O servidor lê os segredos do cofre, baixa as imagens, roda as migrações do banco e sobe tudo.
5. O servidor confere se o site responde. **Se não responder, volta sozinho para a versão
   anterior.**
6. O workflow confere o site de fora.

Para voltar uma versão de propósito, o mesmo workflow é rodado à mão com o identificador do
commit desejado.

## Backup e restauração

- Todo dia, às 03:00 de Brasília, o servidor grava uma cópia do banco no armazenamento e apaga
  as que têm 7 dias ou mais.
- Se a cópia falha, chega um aviso por e-mail, pelo Sentry.
- A restauração para o site, repõe a cópia, religa o site e mostra quantas linhas voltaram. Foi
  testada em produção em 27/11/2026: o site ficou fora por cerca de 5 segundos.

## Segredos

Ficam só no cofre. O servidor os lê com a identidade dele, a cada deploy; nenhuma imagem leva
segredo, e não existe arquivo `.env` em produção. A saída do deploy é pública (o repositório é
público), e os scripts não imprimem segredo: há teste para isso.

## Ver os logs

Sem SSH, os logs são lidos por um comando que passa pelo *run-command* da Azure e devolve as
linhas mais recentes de um serviço, ou só as de uma requisição. O que aparece neles está em
[[Observabilidade]].

## Ver as métricas

As métricas não ficam abertas na internet. São lidas pelo mesmo caminho dos logs: um comando do
*run-command* pede as métricas de dentro do servidor e devolve um resumo. O token que protege as
métricas não sai do backend.

## Limites conhecidos

- **Uma máquina só.** Se ela cai, o site cai até ser religada. O que protege os dados é a
  cópia diária: no pior caso, perde-se um dia.
- **Paradas curtas previstas:** alguns segundos a cada deploy e um reinício de madrugada quando
  uma atualização de segurança pede.
- **A disponibilidade não é medida:** não há monitor externo.

A decisão e as alternativas consideradas:
[ADR-0029](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/adr/ADR-0029-hospedagem-na-azure.md).
Ver também: [[Arquitetura]].
