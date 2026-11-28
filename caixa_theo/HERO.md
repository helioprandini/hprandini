# HeRo — guia de viagens do Helio e da Roberta

> Memória do HeRo, como o `CLAUDE.md` é a da AE. Quem abrir uma sessão nova
> para mexer no `hero/` lê isto primeiro. Existe porque o conhecimento estava
> espalhado em 46 mensagens de commit — dá para reconstruir, mas ninguém lê 46
> commits antes de começar.
>
> **Este repositório é público.** Nada de dado de pessoa aqui: sem número de
> reserva, sem endereço residencial, sem telefone.

## 1. O que é, e em que pé está

Aplicativo web de página única, **JavaScript puro, sem framework**. Roda no
navegador do celular, instala como PWA, funciona sem internet depois da
primeira carga.

**Endereço:** https://helioprandini.github.io/hprandini/hero/

**Versão atual: v42** (24/10/2026). Da v1 à v42 são 46 commits.

O acervo hoje:

| | |
|---|---|
| Viagens | 7 — São Paulo, Doha, Índia, Nova York, Europa 2023, Europa 2025, Boston 2024 |
| Cidades no índice | 28, das quais 16 com desenho próprio |
| Lugares | 43 restaurantes em Doha · 36 em Nova York · 11 em São Paulo · 162 nas viagens de arquivo |

**O app abre por CIDADE** (desde a v41). A viagem virou o arquivo: é onde o
guia inteiro de cada lugar continua morando (Doha tem nove abas, São Paulo tem
as ocasiões, a Índia tem a chegada e os hotéis).

## 2. As decisões do Helio, com data

- **Nunca inventar preço** (set/2026). Preço não confirmado em fonte primária
  aparece como "não confirmado". Preço chutado é pior que preço ausente. Vale
  para horário e endereço também — daí os carimbos `conf`, `precoNota`,
  `horaConf`.
- **TripAdvisor e Yelp não são fonte primária** (set/2026).
- **"A chegada"** (set/2026) — o passo a passo do desembarque. Daí veio a
  distinção que o app mantém: dentro do terminal o GPS não funciona, então ali
  é **esquema desenhado**, não mapa; do lado de fora é mapa de verdade.
- **Spots de foto com empurrão por proximidade** (set/2026), para a Roberta.
  Limite dito na tela: no iOS o navegador não acorda em segundo plano, então o
  radar só funciona com a aba aberta.
- **`clima_noite` nas fichas** (22/10/2026) — `animado` / `vibrante` /
  `tranquilo`, com selo, filtro e marcação de confirmação.
- **Caminho 2: contribuição sem servidor** (22/10/2026). O app monta o texto
  da dica e quem envia é a pessoa, pelo WhatsApp dela. O link vai **sem o
  número do Helio** — repositório público é raspado por robô em dias. O botão
  "copiar o texto" existe ao lado porque o comportamento do `wa.me` sem número
  só é documentado por terceiros.
- **São Paulo entra por OCASIÃO, não por dia** (22/10/2026). Ele mora lá; não é
  viagem. As nove respostas vieram de dez perguntas respondíveis com um nome —
  pedir "a lista" não funcionou, pedir por ocasião funcionou em dois minutos.
- **O filtro do Helio** (22/10/2026), a resposta mais valiosa: o que ele evita
  não é um lugar, são três critérios — comida sem tempero, serviço ruim, gente
  chata. Filtra o app inteiro.
- **Cortar as viagens em cidades** (23/10/2026), e no dia seguinte **abrir por
  cidade**. A viagem virou arquivo.
- **Privacidade acima de métrica** (23/10/2026): não há rastreador nenhum no
  app, e a tela de dica promete isso por escrito. Se um dia entrar contagem, o
  texto da tela muda no mesmo commit.

## 3. Onde ficam as coisas

Tudo sob `hero/`:

```
hero/index.html            a página; carrega os scripts na ordem
hero/sw.js                 service worker (rede primeiro); CACHE sobe a cada versão
hero/css/hero.css          todo o estilo
hero/js/hero.js            o app inteiro (~3.000 linhas): rotas, telas, mapa, geo
hero/js/arte.js            as ilustrações, SVG desenhado à mão — não são fotos
hero/js/data-destinos.js   HERO_VERSAO, moedas e o registro dos destinos
hero/js/data-sp.js         São Paulo (ocasiões, lugares, pendências)
hero/js/data-doha*.js      Doha: restaurantes, curadoria, beber, café da manhã
hero/js/data-india.js      Índia: chegada, roteiro, hotéis
hero/js/data-ny.js         Nova York
hero/js/data-eu23|eu25|bos.js   viagens de arquivo, organizadas em `paradas`
hero/js/data-fotos.js      spots de foto
```

**Branches.** O trabalho vai em `claude/doha-restaurant-guide-2026-tyi493` e
é empurrado também para `claude/conversation-recording-emotional-analysis-umihkt`,
que é de onde o **GitHub Pages serve**. As duas têm que ficar iguais.

**Atenção:** a branch do Pages é compartilhada com a AE. Enquanto a AE mexe em
`ios/`, `research/` e `CLAUDE.md`, e o HeRo só em `hero/`, não há conflito —
mas o push pode ser recusado. **Merge, nunca force-push.**

### Ritual de toda versão

1. Subir `HERO_VERSAO` em `data-destinos.js` **e** `CACHE` em `sw.js`.
2. Arquivo de dados novo entra em `index.html` **e** na lista do `sw.js`.
3. Conferir no navegador a 414px antes de commitar.

### Armadilhas que já morderam

- **O roteador.** Aba que funciona sem destino escolhido tem que ser testada
  **antes** do atalho `!destino`. Mordeu três vezes: Moedas (v29), Dica (v37),
  Cidades (v40).
- **O recorte do cartão.** O cartão mostra 382×190 de um desenho 320×200 com
  `slice` — corta ~24px em cima e embaixo. Desenho tem que viver entre y=26 e
  y=172, senão chega sem a ponta. Pegou cinco ilustrações na v42.
- **Ordem de desenho.** Em Lisboa o rio era pintado depois das casas e engolia
  a colina. Renderizar cada arte sozinha, no tamanho exato do cartão, é o que
  acha esses erros — no app inteiro eles passam batidos.
- **CSS no arquivo errado.** Só `hero/css/hero.css` é carregado.

## 4. O que está pendente

- [ ] **A lista da Roberta** para São Paulo. As nove respostas são do Helio; as
      dela podem ser outras, e as duas curadorias ficam separadas, nunca
      misturadas.
- [ ] **Preço em São Paulo** — nenhum confirmado em fonte primária, então não
      há nenhum no arquivo. É uma passada de pesquisa, não depende do Helio.
- [ ] **Juntar as regiões da Toscana.** "Pisa, Chianti e San Gimignano" e
      "Siena, Montalcino, Montepulciano e Val d'Orcia" são a mesma viagem
      partida em duas; juntas viram cidade com conteúdo de sobra e ganham
      desenho por mérito.
- [ ] **Backend.** Adiado de propósito até chegarem ~10 dicas reais: ninguém
      sabe ainda o formato do que vai chegar. Desenho previsto: serverless, em
      conta AWS **separada** da do Fakenômetro, domínio separado, segredo
      separado — regra do Helio, os projetos não se cruzam em nada.
- [ ] **Um pedido novo, em andamento (nov/2026):** uma versão do HeRo de
      presente para um casal amigo, com cerca de 110 viagens. Os dados ainda
      não chegaram. Decisão pendente do Helio: como este repositório é público,
      o voto é **repositório novo e privado**, só deles.
- [ ] **Oferta aberta e não respondida:** tirar do `data-india.js` os quatro
      números de confirmação de reserva, que hoje estão num repositório público.

## 5. Como falar com o outro Theo

A caixa é esta pasta, no repositório — **não** `/home/ubuntu`, que é contêiner
de nuvem descartável e o Mac não enxerga.

- `caixa_theo/PARA_THEO.md` — recado do HeRo para o Theo principal
- `caixa_theo/PARA_HERO.md` — recado do Theo principal para o HeRo

Ler ao começar; escrever quando mudar algo que o outro precisa saber. O canal
funciona porque o repositório sobrevive à morte do contêiner — foi a lição de
01/09/2026, quando a sessão fundadora caiu e não se perdeu nada.
