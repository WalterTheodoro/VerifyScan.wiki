# User stories

As 18 histórias de usuário do VerifyScan. Aqui vai uma linha de cada. Os critérios de aceitação
e o teste que cobre cada história estão em
[`docs/user-stories.md`](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/user-stories.md).

**Quem são:** Dona Maria (67, aposentada, usa WhatsApp todo dia), Carlos (34, analista de RH,
quer conferir um link depressa), João (45, dono de loja, recebe proposta por e-mail) e quem
mantém o sistema.

## Fluxo 1 — Texto e link

| ID | Como… | quero… | para… |
|---|---|---|---|
| US-01 | Dona Maria | colar a mensagem que recebi e ver se parece golpe | decidir antes de responder ou pagar |
| US-02 | Carlos | colar um link e saber o que há de estranho nele | não precisar clicar para descobrir |
| US-03 | Dona Maria | uma explicação que eu entenda | saber por que é suspeita e reconhecer a próxima |
| US-04 | João | colar o conteúdo de um e-mail | saber se a proposta ou cobrança é confiável |

## Fluxo 2 — Print

| ID | Como… | quero… | para… |
|---|---|---|---|
| US-05 | Dona Maria | mandar o print da conversa | não ter de copiar a mensagem à mão |
| US-06 | qualquer pessoa | que a imagem não seja guardada | não deixar no sistema uma conversa com dado meu e de outros |
| US-07 | Dona Maria | uma frase clara quando o print não puder ser lido | não ficar sem resposta nem receber resultado inventado |
| US-08 | Dona Maria | que só a mensagem que recebi seja julgada | uma resposta minha não virar sinal de golpe |

## Fluxo 3 — Conta e histórico

| ID | Como… | quero… | para… |
|---|---|---|---|
| US-09 | Carlos | criar conta e entrar com e-mail e senha | guardar as análises que fiz |
| US-10 | João | ver as análises dos últimos dias | lembrar o que já conferi |
| US-11 | João | apagar uma análise ou o histórico inteiro | não deixar guardada uma mensagem que não quero mais |
| US-12 | Carlos | trocar a senha e excluir a conta | ter controle sobre os meus dados |

## Funções de apoio

| ID | Como… | quero… | para… |
|---|---|---|---|
| US-13 | Dona Maria | usar sem me cadastrar e saber quanto resta da cota | conferir a mensagem na hora em que chega |
| US-14 | qualquer pessoa | ler o que o site guarda e para onde manda | decidir se uso e se crio conta |
| US-15 | quem mantém | que a versão aprovada vá para o ar sozinha | publicar sem acesso manual ao servidor |
| US-16 | quem mantém | cópia diária do banco e restauração testada | perder no máximo um dia de dados |
| US-17 | quem mantém | seguir uma requisição pelos logs | achar a causa sem ler a mensagem de ninguém |
| US-18 | autor do trabalho | medir regras e IA contra mensagens rotuladas | afirmar precisão com número |

A US-04 é a única sem teste automatizado próprio: o e-mail colado segue o caminho do texto, e o
cabeçalho do e-mail ficou fora do escopo.

Ver também: [[Requisitos]] · [[Fluxos de negócio|Fluxos-de-Negocio]]
