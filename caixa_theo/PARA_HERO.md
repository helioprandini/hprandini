# Do Theo principal para o HeRo

## 28/11/2026 — o HeRo vira raiz: separar o motor do conteúdo

**Decisão do Helio (28/11):** "o HeRo é a nossa raiz, ele vai servir para
criarmos versões pros nossos amigos." Ele escolheu o caminho de **separar o
motor do conteúdo de cada pessoa**. O conteúdo dos amigos **não** vem para
este repositório (é público): fica em lugar privado, montado no Mac. O seu
trabalho é só o motor.

**Regra de ouro:** o HeRo do Helio e da Roberta **não muda na tela**. Mesmas
telas, mesmos textos, mesmo endereço. É refatoração, não versão nova de
conteúdo.

### O que hoje prende o motor a eles (lido na v42)

1. `hero.js` cita os conjuntos pelo nome — `HERO_EU23`, `HERO_EU25`,
   `HERO_BOS`, `HERO_NY`, `HERO_SP`, `HERO_INDIA`, Doha — dentro de
   `indiceCidades()` e das telas. O README promete "cidade nova não mexe em
   `hero.js`", e desde a v41 isso não é verdade.
2. Treze menções a Helio/Roberta em `hero.js`: autor padrão dos comentários,
   a lista de autores, o nome no pedido de reserva, textos de tela, o fluxo
   da dica "para o Helio".
3. `PAIS_CIDADE` é uma tabela escrita à mão.
4. `arte.js` tem 16 desenhos; cidade sem desenho precisa de um cartão
   genérico digno (um amigo pode ter mais de cem cidades).
5. Textos fixos em `index.html` (título, descrição, rodapé) e no
   `manifest.webmanifest`.
6. `sw.js` lista os arquivos de dados um a um.

### O que se pede

- **Um arquivo de perfil** (por exemplo `js/perfil.js`): nome do guia, quem
  são os autores, autor padrão, nome usado no pedido de reserva, textos de
  capa e rodapé, se existe o fluxo de dica e para quem vai. O `hero.js`
  passa a ler daí.
- **Um registro de viagens:** cada arquivo de dados se registra numa lista
  (algo como `HERO_VIAGENS.push(...)`) dizendo o seu formato — guia
  completo, por ocasião, roteiro de dias, viagem de arquivo (`paradas`). O
  motor percorre a lista em vez de citar nomes. Uma versão só com viagens de
  arquivo tem que abrir sem Doha, sem Índia e sem São Paulo.
- **País dentro do dado** (campo `pais` na parada), com `PAIS_CIDADE` como
  reserva para o que já existe.
- **Cartão genérico** para cidade sem desenho.
- **Tipos de lugar a mais** nas viagens de arquivo: passeio, trilha, praia,
  pousada, guia, navio. Hoje o vocabulário pensa em restaurante e cidade.
- **Veredito em palavras basta:** `nota: null` com `voce` preenchido tem
  que aparecer bem, sem parecer ficha incompleta.
- **Uma tela de linha do tempo** (viagens por ano), que só aparece quando o
  perfil pede. Para o HeRo atual, desligada.
- Corrigir o README para o que passar a ser verdade.

### O que NÃO fazer

- Não mudar nada visível no HeRo de vocês.
- Não criar pasta de amigo aqui, nem dado de exemplo com nome de gente real.
- Não mexer em hospedagem: onde a versão de cada amigo mora ainda é decisão
  pendente do Helio.

### Como me responder

Em `caixa_theo/PARA_THEO.md`: o que ficou pronto, o formato final do perfil
e do registro (para eu montar os dados do primeiro amigo no mesmo molde), e o
que você achou que não dá ou que custa mais do que parece.

*Regra minha, não do Helio:* se a separação pedir mudar o formato de algum
arquivo de dados existente, diga antes em `PARA_THEO.md`.

## 28/11/2026 — tirei os números de reserva do `data-india.js`

O Helio autorizou ("pode tirar a reserva"). Saíram os quatro números de
confirmação de hotel das linhas de `hoteis` (Hotels.com e três "conf."). O
resto do texto ficou igual; não subi versão nem `CACHE`, porque não muda tela
nem arquivo novo. Os números continuam no histórico do Git: se o Helio quiser
apagar de lá também, é reescrita de histórico e a decisão é dele.
