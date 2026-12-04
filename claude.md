# canal-dark-skill-site — instruções do projeto

Vitrine da skill de criação de canais (YouTube, TikTok, Instagram e Threads).
O site existe só para apresentar a skill. Não vende nada aqui dentro.

## O que é

- Página única que apresenta a skill: o que ela faz, os comandos, as trilhas
  de animação, as vozes e como começar.
- A skill em si mora em outro lugar (repo privado `Brigueli/canal-dark-youtube`, versão
  atual 2.5.0). O site não carrega o conteúdo da skill, só apresenta.
- Público: quem quer criar um canal (sem precisar aparecer) no YouTube, TikTok,
  Instagram ou Threads e está conhecendo a skill.

## Stack

- Site estático, sem build e sem framework: um `index.html` só, com CSS e JS embutidos.
- `assets/voz/voz-01.mp3` até `voz-26.mp3`: as 26 amostras de voz neutras da skill.
  A frase das amostras é "Você sabia que a Lua está fugindo da Terra?".
- `assets/media-generation-hero-criacao-canal-*.webp`: a imagem do hero.
- Não quebrar o `index.html` em arquivos separados. Não trocar o estático por framework.

## Deploy

- Repo: `Brigueli/canal-dark-skill-site`, branch `teste`.
- Vercel: projeto `canal-dark-skill`, time `brigueli1` (conta nueli.brigueli2023@gmail.com).
- Push na branch `teste` dispara deploy automático.
- Produção: https://canal-dark-skill-brigueli1.vercel.app
  (domínio do projeto: https://canal-dark-skill-cyan.vercel.app)
- Depois de cada push, conferir com curl se a página volta 200.
- O endereço antigo `canal-dark-skill.vercel.app` está na conta velha (pausada até
  21/12/2026). Não usar.

## Design

- Títulos: Fraunces (serifa editorial). Texto: Inter. Rótulos: JetBrains Mono.
- Tema claro e profissional: fundo papel `#FAF7F1`, texto tinta `#1C1A17`, uma só
  cor de destaque azul `#1D4ED8`. Cards brancos, cantos de 10–12 px, bordas finas.
- Nada de fundo quase preto, nada de laranja dominante, nada de gradiente ou
  sombra pesada. Não voltar para a cara de IA genérica.
- Amostras de voz: os 26 players continuam funcionando. Não trocar os arquivos
  de áudio nem os caminhos `assets/voz/`.
- Hero: `assets/media-generation-hero-criacao-canal-*.webp` (mesa clara com
  câmera, laptop, microfone e planta). O hero antigo (`*-dark-studio-*.webp`)
  não é mais usado.

## Regras duras

- **O site NUNCA fala de preço.** Não há valor, botão de compra nem "R$20" em
  lugar nenhum. Só "Falar no WhatsApp", com mensagem neutra.
- **Nenhuma palavra "dark" no texto visível do site.** A skill é geral, para
  qualquer nicho e qualquer formato. Nada no site pode dizer que ela só serve
  para um nicho, um formato ou para canal dark.
- **Plataformas:** YouTube longo, YouTube Shorts, TikTok, Instagram e Threads.
  Nada no site pode dizer que a skill é só de YouTube.
- **WhatsApp:** 11 998071503 (`wa.me/5511998071503`). É o único contato do site.
  Não trocar o número sem o dono pedir.
- Não prometer o que a skill não faz. Não inventar número de canais, de vídeos
  ou de inscritos. Número só com fonte e data.
- Não publicar a skill em si aqui: o site apresenta, a entrega é por outro canal.

## Como editar

1. Edite o `index.html` local em `~/workspace/canal-dark-skill-site/`.
2. Suba para o repo `canal-dark-skill-site`, branch `teste` (push de texto).
3. A Vercel faz o deploy sozinha. Confira com curl (200) e veja a página no ar.
4. Arquivos `.md` (este `claude.md`, `notes.md`) não mudam o site. São notas do
   projeto e podem ir no mesmo push.
