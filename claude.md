# fabrica-de-canais-site — instruções do projeto

Vitrine da skill Fábrica de Canais. O site existe só para apresentar a skill.
Não vende nada aqui dentro.

## O que é

- Página única que apresenta a skill Fábrica de Canais: o que ela faz, os comandos, as trilhas
  visuais, as vozes e como começar.
- A skill em si mora em outro lugar (repo privado `Brigueli/canal-dark-youtube`, versão
  atual 3.0.0). O site não carrega o conteúdo da skill, só apresenta.
- Público: quem quer criar um canal (sem rosto) no YouTube, TikTok, Instagram ou Threads
  e está conhecendo a skill.

## Stack

- Site estático, sem build e sem framework: um `index.html` só, com CSS e JS embutidos.
- `assets/voz/voz-01.mp3` até `voz-26.mp3`: as 26 amostras de voz neutras da skill.
  A frase das amostras é "Você sabia que a Lua está fugindo da Terra?".
- `assets/media-generation-hero-dark-studio-*.webp`: a imagem do hero. Não trocar:
  o hero é o mesmo do site no ar, por ordem do dono (04/12/2026).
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
- **A renomeação para Fábrica de Canais (v3.0.0, 04/12/2026) foi feita SÓ no local.
  Nada de push, renome de repo ou mudança na Vercel sem ordem do dono.**

## Design

- Títulos: Fraunces (serifa editorial). Texto: Inter. Rótulos: JetBrains Mono.
- Fundo quase preto `#0D0D0F`. Cantos retos (6 px). Bordas finas.
- Laranja `#FF5C1A` só em detalhes. Não voltar para a cara de IA genérica
  (gradiente roxo, cantos redondos, tudo colorido).
- **Não mexer no visual:** tema escuro, cores, layout, estrutura e hero ficam
  exatamente como estão. Só o texto muda (nome novo, plataformas, números da
  versão atual). O dono pediu isso em 04/12/2026 depois de reverter um tema claro.
- Amostras de voz: os 26 players continuam funcionando. Não trocar os arquivos
  de áudio nem os caminhos `assets/voz/`.

## Regras duras

- **O site NUNCA fala de preço.** Não há valor, botão de compra nem "R$" em
  lugar nenhum. Só "Falar no WhatsApp", com mensagem neutra.
- **WhatsApp:** 11 998071503 (`wa.me/5511998071503`). É o único contato do site.
  Não trocar o número sem o dono pedir.
- **Zero "dark" em texto visível.** O nome antigo só sobrevive no nome do arquivo
  do hero (`assets/media-generation-hero-dark-studio-*.webp`), que não é texto
  visível e não pode ser trocado. Não usar "dark" em título, meta, alt, texto ou
  comentário.
- Não prometer o que a skill não faz. Não inventar número de canais, de vídeos
  ou de inscritos. Número só com fonte e data.
- Não publicar a skill em si aqui: o site apresenta, a entrega é por outro canal.

## Como editar

1. Edite o `index.html` local em `~/workspace/fabrica-de-canais-site/`.
2. Suba para o repo `canal-dark-skill-site`, branch `teste` (push de texto) — **só
   quando o dono pedir**.
3. A Vercel faz o deploy sozinha. Confira com curl (200) e veja a página no ar.
4. Arquivos `.md` (este `claude.md`, `notes.md`) não mudam o site. São notas do
   projeto e podem ir no mesmo push.
