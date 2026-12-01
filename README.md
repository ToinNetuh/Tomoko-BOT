<div align="center">

<a href="#comandos"><img src="docs/readme/cabecalho.svg" width="100%" alt="Tomoko, a bot do zap do Toin: 95 comandos"></a>

<a href="#comandos"><img src="docs/readme/tomoko-ficha.gif" width="440" alt="Tomoko segurando a placa da ficha criminal"></a>

<sub><i>ficha corrida: 95 comandos, nenhum amigo</i></sub>

</div>

<p align="center">
<img src="https://img.shields.io/badge/código-privado-ff3344?style=for-the-badge&labelColor=0a0a0a" alt="código privado">
<img src="https://img.shields.io/badge/protótipo-em%20breve-7ee26b?style=for-the-badge&labelColor=0a0a0a" alt="protótipo em breve">
<img src="https://img.shields.io/badge/WhatsApp%20·%20Discord%20·%20Telegram-f4f4f4?style=for-the-badge&labelColor=0a0a0a" alt="WhatsApp, Discord e Telegram">
</p>

> [!NOTE]
> Este repositório é a vitrine da Tomoko. O código dela ainda é privado: o protótipo aberto sai em breve. Dá uma ⭐ para saber quando chegar.

A **Tomoko** é uma bot de WhatsApp. Ela baixa música e vídeo, faz figurinha de qualquer coisa, conversa com IA, joga pôquer, dominó e Pokémon com o grupo, e ainda avisa feriado, placar de futebol e cotação do dólar. Também conversa pelo Discord e pelo Telegram.

<div align="center">

| 🎵 música | 🖼️ figurinha | 🤖 IA | 🎮 jogos | 🐉 pokémon |
|:--:|:--:|:--:|:--:|:--:|
| MP3, vídeo e Shazam | de foto, vídeo, GIF ou texto | conversa, resume, traduz | pôquer, cassino, dominó, GBA | pesca, missões, IVs, fusão |

</div>

### Como chamar

- Todo comando começa com **`*`**, tipo `*figurinha` ou `*clima goiania go`.
- Para conversar com ela, é só **marcar a Tomoko** na mensagem.
- `*menu` mostra tudo, separado por categoria, direto no zap.

<h2 id="comandos">Os 95 comandos</h2>

<a href="#comandos"><img src="docs/readme/cat-musica.svg" width="100%" alt="Músicas: 6 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*musica nome` | baixa MP3 |
| `*shazam` | responde um áudio/vídeo e descobre a música |
| `*shazamvoz` | música + transcrição do que foi falado, numa resposta só |
| `*playlist` | tudo que o \*shazam achou neste chat, com link |
| `*play nome ou URL` | baixa o vídeo na menor resolução |
| `1 a 8` | escolhe da lista de resultados |

<a href="#comandos"><img src="docs/readme/cat-figurinhas.svg" width="100%" alt="Figurinhas / Mídia: 16 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*figurinha` | sticker de imagem, vídeo ou GIF (num álbum, faz de todas) |
| `*album` | manda várias fotos juntas com essa legenda: todas viram figurinha |
| `*hd` | melhora foto, figurinha (até animada) ou GIF |
| `*fluidez` | deixa figurinha animada ou GIF mais fluida (mais quadros) |
| `*testefoda` | sua foto (ou de quem marcar) na tela do tablet, em figurinha |
| `*figurinha enquadrado` | sem corte, fundo transparente |
| `*figurinha circulo` | máscara circular |
| `*figurinha round` | cantos arredondados |
| `*figurinha URL` | sticker de link de imagem/GIF |
| `*figurinha texto cor texto` | sticker só com texto |
| `*stxt texto` | texto de meme na imagem/GIF |
| `*sfire` | adiciona 🔥 no sticker/imagem |
| `*roubar` | rouba a figurinha de outra pessoa |
| `*togif` | sticker animado vira GIF |
| `*foto` | sticker vira imagem |
| `*send` | reenvia o conteúdo de qualquer msg |

<a href="#comandos"><img src="docs/readme/cat-pdf.svg" width="100%" alt="PDF: 2 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*pdf` | imagem/figurinha vira PDF |
| `*gerarpdf tema` | gera um documento PDF com IA |

<a href="#comandos"><img src="docs/readme/cat-futebol.svg" width="100%" alt="Futebol: 5 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*placar` | Copa do Mundo ao vivo |
| `*placar brasileirao` | Brasileirão |
| `*placar serie b` | Série B |
| `*placar eliminatorias` | Eliminatórias |
| `*copaativar` | liga/desliga aviso de gol no grupo |

<a href="#comandos"><img src="docs/readme/cat-utilidades.svg" width="100%" alt="Utilidades: 26 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*er jogo` | port nativo pra Windows de jogo antigo (recomp.gg), ex: \*er mega man x (a ROM é sua) |
| `*download nome` | baixa programa antigo do archive.org (ou cola o link), ex: \*download winzip. ROM não |
| `*tse` | pesquisas do 2º turno pra presidente |
| `*apu` | apuração ao vivo do 2º turno (TSE) |
| `*dolar` | cotação do dólar (hoje / 5d / 6m / 1a) |
| `*cambio` | todas as moedas; \*euro, \*libra, \*iene, \*peso, \*cambio yuan 6m... em gráfico |
| `*combustivel uf` | preço da gasolina, etanol, diesel e gás no estado (depois, \*combustivel sozinho já usa o seu) |
| `*transcrever` | responde um áudio/vídeo e vira texto |
| `*vozpratexto on/off` | transcreve sozinha toda nota de voz do chat (só o dono liga) |
| `*vozativar kobayashi` | liga o modo voz já com a voz escolhida (shinobu, cartman, maecafe, kobayashi) |
| `*sotaque` | responde um áudio e ela chuta de onde a pessoa é |
| `*feriados uf` | próximos feriados nacionais e do estado (lembra o estado) |
| `*avisoferiado on/off` | aviso na véspera de feriado, ao meio-dia (ligado nos grupos; teste mostra a prévia) |
| `*modopolitica on/off` | liga o lado político da Tomoko e o jingle no chat (padrão: desligado, só o dono) |
| `*salario 4500` | salário líquido com INSS e IR de 2026 (\*salario 4500 2dep) |
| `*clima cidade uf` | banner do clima, ex: \*clima goiania go (depois, \*clima sozinho já usa sua cidade) |
| `*climav cidade uf` | o mesmo em cartão vertical |
| `*traduz idioma` | traduz a msg respondida |
| `*resume` | resume a msg respondida |
| `*corrige` | corrige o texto respondido |
| `*sortear op1 op2...` | sorteia uma opção |
| `*lembrete Xmin/seg/hr` | timer |
| `*qrcode texto` | gera QR code |
| `*link URL` | processa/baixa link |
| `*ping` | testa a latência |
| `*blacklist` | lista os bloqueados |

<a href="#comandos"><img src="docs/readme/cat-ia.svg" width="100%" alt="IA: 3 comandos"></a>

| comando | o que faz |
|:--|:--|
| `me menciona` | conversa comigo |
| `*gerar imagem prompt` | gera imagem por IA |
| `*trocar ia` | alterna entre Groq e Ollama |

<a href="#comandos"><img src="docs/readme/cat-diversao.svg" width="100%" alt="Diversão: 5 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*piada` | conta uma piada |
| `*curiosidade` | fato inusitado |
| `*viado` | ehehe |
| `*meow` | meow |
| `*ct palavra` | cifra de César |

<a href="#comandos"><img src="docs/readme/cat-games.svg" width="100%" alt="Games: 11 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*lol nick#tag` | perfil do League of Legends |
| `*pokersolo / *pokerduo N` | poker |
| `*check *call *fold *allin *raise N` | ações no poker |
| `*cassino` | cassino |
| `*sorteio` | entra no sorteio |
| `*gartic / *dica` | jogo gartic |
| `*domino @pessoa` | inicia dominó |
| `*jogar X-Y / *passar / *aceitar` | ações no dominó |
| `*gba / *screen` | emulador de GBA |
| `*spire` | Slay the Spire |
| `*stand / *flecha / *girar` | jogo de Stand/JoJo |

<a href="#comandos"><img src="docs/readme/cat-pokemon.svg" width="100%" alt="Pokémon: 9 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*pescar` | pesca um Pokémon |
| `*pescarall` | pesca todos os disponíveis |
| `*iv` | mostra os IVs do Pokémon |
| `*fusao poke1 poke2` | fusão visual |
| `*lojacomida / *alimentar` | comida |
| `*missao / *coletarmissao` | missões |
| `*pokeafk` | modo AFK do Pokémon |
| `*captura on/off` | liga a captura no grupo |
| `*centro` | centro Pokémon |

<a href="#comandos"><img src="docs/readme/cat-grupo.svg" width="100%" alt="Grupo / Memória: 12 comandos"></a>

| comando | o que faz |
|:--|:--|
| `*at` | reação e lista de grupos |
| `*ap` | mostra o aparelho de quem mandou a msg |
| `*arquivos` | print das pastas do bot |
| `*ata` | ATA do grupo |
| `*infoa` | info dos admins |
| `*afk / *allafk` | modo AFK |
| `*ensinar fato` | ensina algo pra minha memória |
| `*ensinar grupo: fato` | ensina sobre o grupo |
| `*memoria` | o que aprendi sobre você |
| `*esquecerme` | apaga a sua memória |
| `*daily` | recompensa diária |
| `*telegram / *discord` | Telegram e vincular Discord |

<div align="center">

<a href="#comandos"><img src="docs/readme/rodape.svg" width="100%" alt="つづく: a Tomoko ainda está aprendendo a falar com gente"></a>

<sub>Quer testar antes? Me chama no <a href="https://wa.me/5562996638900?text=Ol%C3%A1%2C%20Toin!%20Vim%20pelo%20repo%20da%20Tomoko.">WhatsApp</a> ou no <a href="https://discord.com/users/428643172936056842">Discord</a> · <a href="https://toinnetuh.com.br">toinnetuh.com.br</a></sub>

</div>
