# Arquitetura

A visão geral do sistema. Os três diagramas C4 (contexto, contêineres e implantação na Azure),
com a leitura de cada um, estão em
[`docs/arquitetura.md`](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/arquitetura.md).
Aqui ficam o primeiro deles e o resumo dos outros dois.

## Contexto (C4, nível 1)

```mermaid
flowchart TB
    pessoa(["<b>Pessoa</b><br/>[Pessoa]<br/>Recebeu uma mensagem suspeita<br/>e quer saber se é golpe"]):::pessoa
    mantenedor(["<b>Quem mantém</b><br/>[Pessoa]<br/>Escreve o código e<br/>acompanha o sistema"]):::pessoa

    vs["<b>VerifyScan</b><br/>[Sistema]<br/>Recebe texto, link ou print e devolve<br/>o nível de risco, os motivos e o que fazer"]:::sistema

    anthropic["<b>Anthropic (Claude)</b><br/>[Sistema externo]<br/>Lê o print e escreve a explicação"]:::externo
    gsb["<b>Google Safe Browsing</b><br/>[Sistema externo]<br/>Lista de sites perigosos"]:::externo
    vt["<b>VirusTotal</b><br/>[Sistema externo]<br/>Reputação de domínios"]:::externo
    sentry["<b>Sentry</b><br/>[Sistema externo]<br/>Recebe os avisos de erro"]:::externo
    github["<b>GitHub</b><br/>[Sistema externo]<br/>Código, testes, imagens e deploy"]:::externo
    sonar["<b>SonarQube Cloud</b><br/>[Sistema externo]<br/>Análise estática e cobertura"]:::externo

    pessoa -->|"Envia a mensagem e lê o resultado<br/>[HTTPS]"| vs
    mantenedor -->|"Envia o código"| github
    github -->|"Publica a versão aprovada"| vs
    github -->|"Envia código e cobertura"| sonar
    vs -->|"Mensagem e print, só como dado<br/>[HTTPS]"| anthropic
    vs -->|"Só o domínio do link<br/>[HTTPS]"| gsb
    vs -->|"Só o domínio do link<br/>[HTTPS]"| vt
    vs -->|"Erros, só com metadado<br/>[HTTPS]"| sentry

    classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
    classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef externo fill:#666666,stroke:#444444,color:#ffffff
```

A pessoa só fala com o VerifyScan. O VerifyScan fala com quatro serviços de fora, e a análise
não depende da resposta de nenhum deles: sem a Anthropic, o resultado sai só das regras
próprias; sem as bases de reputação, sai sem essa consulta, com aviso. O que vai para cada um é
o mínimo, e está escrito na seta.

## Contêineres (C4, nível 2), em resumo

Quatro partes, em fila:

| Contêiner | Tecnologia | O que faz |
|---|---|---|
| Caddy | proxy reverso | recebe o HTTPS, cuida do certificado; é o único com porta aberta |
| Frontend | Next.js, TypeScript | entrega as telas e repassa as chamadas ao backend |
| Backend | Python, FastAPI | regras de risco, leitura do print, IA, reputação, contas e histórico |
| Banco | PostgreSQL 16 | contas, sessões, análises, cota de uso e cache da reputação |

O navegador nunca fala direto com o backend. As regras de risco rodam primeiro e sozinhas; a
reputação e a IA vêm depois, cada uma com um tempo limite.

## Implantação, em resumo

Tudo roda numa máquina virtual na Azure, no Chile, com Docker Compose. Só as portas 80 e 443
estão abertas; não há SSH. O GitHub Actions testa cada versão, constrói as imagens e manda a
máquina publicá-las; os segredos ficam num cofre (Key Vault), e a cópia diária do banco, num
armazenamento separado (Blob Storage), por 7 dias. O passo a passo está em [[Deploy]].

## O que mudou em relação ao RFC

O desenho inicial previa OCR com Tesseract, cache no Redis e um analisador de e-mail. O print
passou a ser lido por IA com visão, o cache foi para o PostgreSQL e o e-mail colado é analisado
como texto. A tabela completa, com o porquê de cada mudança, está no fim de
[`docs/arquitetura.md`](https://github.com/WalterTheodoro/VerifyScan/blob/master/docs/arquitetura.md),
e as decisões, em [[Decisões|Decisoes]].
