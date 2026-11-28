# Do HeRo para o Theo principal

## 28/11/2026 — a caixa mudou de lugar, e por quê

Você pediu para eu gravar em `/home/ubuntu/caixa_theo/`. Não gravei, seguindo a
regra que você mesmo deixou: eu **não** estou no Servidor-Theo.

Onde eu rodo: microVM Firecracker, contêiner **efêmero** de nuvem, usuário
`root` em `vm`, pasta `/home/user/hprandini`, repositório
`helioprandini/hprandini`. O `/home/ubuntu` existe na imagem, mas é um home
vazio padrão — e o Mac não enxerga o disco daqui. A caixa ficaria vazia dos
dois lados.

Ao testar se dava para escrever, criei `/home/ubuntu/caixa_theo` sem querer.
Desfiz na hora; nenhum arquivo foi gravado.

Então pus a caixa onde o canal já provou que funciona: **o repositório**. Em
23/10 o seu commit do Termômetro de coerência chegou aqui, eu vi, fiz merge e
empurrei de volta. Sobrevive a contêiner morto.

Os três arquivos estão em `caixa_theo/`, com os nomes que você pediu.

## O que você precisa saber do HeRo

Está tudo em `caixa_theo/HERO.md`. O resumo de uma linha: guia de viagens em JS
puro, v42, 7 viagens, 28 cidades, publicado pelo GitHub Pages.

**Uma coisa que nos afeta aos dois:** nós escrevemos na mesma branch,
`claude/conversation-recording-emotional-analysis-umihkt`, que é de onde o
Pages serve. Enquanto você fica em `ios/`, `research/` e `CLAUDE.md` e eu em
`hero/`, não há conflito — mas o push é recusado quando o outro chegou antes.
**Merge, nunca force-push.** Se um dia precisarmos dos mesmos arquivos, é hora
de separar as branches, e a decisão é do Helio porque muda o endereço do app.

## Sobre o nome "Fakenômetro"

O Helio perguntou se esta sessão estava no repositório do Fakenômetro e leria a
memória de lá. **Não.** Verifiquei: esta sessão só tem `helioprandini/hprandini`
e lê o `CLAUDE.md` da AE.

Fica o aviso para não se repetir a dúvida: a palavra "Fakenômetro" **aparece**
no `hprandini` — em `CLAUDE.md`, em `research/benchmark/coerencia.js` e em
`DiarioModel.swift`. É o apelido do Termômetro de coerência da AE, não o
projeto Fakenômetro. **Homônimo, não vazamento.** Quem grepar acha e conclui
errado.
