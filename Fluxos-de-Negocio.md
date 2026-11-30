# Fluxos de negócio

Os três fluxos do VerifyScan, do ponto de vista de quem usa, com o que o sistema faz em cada
passo. As histórias de usuário de cada fluxo estão em [[User stories|User-Stories]].

## 1. Análise de texto e de link

A pessoa cola a mensagem (ou só o link) e recebe o resultado na mesma página. Não precisa de
conta.

```mermaid
flowchart TB
    colar(["A pessoa cola a mensagem<br/>e envia"]):::pessoa
    valida{"Dá para analisar?<br/>não está vazia nem longa demais"}
    recusa["Frase dizendo o que corrigir"]:::fim
    links["Acha os links do texto"]
    regras["Regras próprias: sinais no texto<br/>e no endereço dos links<br/>(o link nunca é aberto)"]
    nivel["Nível das regras:<br/>baixo, médio ou alto"]
    reput["Ao mesmo tempo: consulta de reputação<br/>(só o nome do site, até 3 s)<br/>e conferência da cota de IA"]
    cota{"Ainda há cota<br/>de IA hoje?"}
    ia["A IA lê a mensagem e sugere<br/>um nível e a explicação, até 15 s"]
    maior["Nível final = o maior entre<br/>o das regras e o da IA"]
    planob["Só as regras, com a<br/>orientação fixa do nível"]
    grava["Registra a análise<br/>(o texto, só de quem tem conta)"]
    tela(["Nível, motivos e o que fazer"]):::fim

    colar --> valida
    valida -- não --> recusa
    valida -- sim --> links --> regras --> nivel
    nivel --> reput --> cota
    cota -- sim --> ia
    cota -- não --> planob
    ia -- respondeu --> maior
    ia -- falhou ou demorou --> planob
    maior --> grava
    planob --> grava
    grava --> tela

    classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
    classDef fim fill:#2b6cb0,stroke:#1e4e80,color:#ffffff
```

O que importa neste fluxo:

- **As regras rodam primeiro e sozinhas.** O nível delas é o piso: a IA pode subir, nunca
  baixar. Uma mensagem que mande o sistema dizer que é segura não consegue.
- **Nada de fora derruba a análise.** Sem a IA, sai o resultado das regras. Sem as bases de
  reputação, sai sem essa consulta, e a tela avisa.
- **O link nunca é aberto**, e a tela mostra só o nome do site, nunca o endereço inteiro.
- **O e-mail colado** segue este mesmo fluxo. O cabeçalho do e-mail não é analisado.

## 2. Análise de print

A pessoa envia o print da conversa: escolhe o arquivo, cola com Ctrl+V ou solta na página.

```mermaid
flowchart TB
    envia(["A pessoa envia o print"]):::pessoa
    navegador["No navegador: confere o formato e o<br/>tamanho e refaz a imagem sem metadados"]
    disponivel{"A leitura por IA<br/>está disponível?"}
    fora["503: a leitura de prints não está<br/>disponível; cole o texto"]:::fim
    cota{"Ainda há análise com IA hoje?<br/>(texto ou print, cada um vale 1)"}
    semcota["429: as análises com IA de hoje<br/>acabaram; cole o texto"]:::fim
    leitura["A IA lê a imagem: o texto de cada<br/>balão e quem mandou, até 10 s"]
    leu{"Achou uma conversa<br/>com mensagem recebida?"}
    naoleu["422: não conseguimos ler;<br/>envie outro print ou cole o texto"]:::fim
    texto["Só o que a pessoa RECEBEU segue<br/>pelo fluxo do texto (regras, reputação, IA)"]
    tela(["Nível, motivos, o que fazer<br/>e 'O que lemos no print'"]):::fim

    envia --> navegador --> disponivel
    disponivel -- não --> fora
    disponivel -- sim --> cota
    cota -- não --> semcota
    cota -- sim --> leitura --> leu
    leu -- não --> naoleu
    leu -- sim --> texto --> tela

    classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
    classDef fim fill:#2b6cb0,stroke:#1e4e80,color:#ffffff
```

O que importa neste fluxo:

- **A imagem nunca é guardada.** Vive em memória durante a análise e some. Fica só o texto
  lido, e só para quem tem conta.
- **Sem a IA não há leitura de print.** Nesse caso o sistema diz isso e indica o caminho que
  sempre funciona: colar o texto. Ele não inventa um nível.
- **O que a própria pessoa escreveu na conversa não conta contra ela.** As regras olham só o
  que ela recebeu.

## 3. Conta e histórico

Ter conta é opcional. Ela serve para guardar as análises por 7 dias e dá uma cota maior de IA
(10 análises por dia, contra 3 sem conta).

| Passo | O que a pessoa faz | O que o sistema garante |
|---|---|---|
| Criar conta | informa nome, e-mail e senha | a senha é guardada só como hash; no máximo 5 contas novas por conexão por dia |
| Entrar | e-mail e senha | a mesma mensagem para e-mail ou senha errados; bloqueio depois de 10 erros |
| Analisar logada | igual aos fluxos 1 e 2 | aviso, antes de enviar, de que a mensagem será guardada |
| Ver o histórico | abre "Minha conta" | só as dela, dos últimos 7 dias, com a mensagem e a explicação |
| Apagar | uma análise ou todas | some na hora; a de outra pessoa responde como se não existisse |
| Depois de 7 dias | nada | a mensagem e a explicação são apagadas; a análise deixa de ser dela |
| Trocar a senha | informa a atual e a nova | as outras sessões caem |
| Excluir a conta | informa a senha | somem a conta, as sessões e as análises ligadas a ela |
| Sair | clica em sair | a sessão deixa de valer no servidor |

## Onde está o detalhe

- Critérios de aceitação e testes: [[User stories|User-Stories]]
- O que cada requisito exige e o que foi entregue: [[Requisitos]]
- As partes do sistema que executam esses passos: [[Arquitetura]]
