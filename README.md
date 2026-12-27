# Kabul Spy — Edição Estendida (Commodore 64)

**Português** · [English](#kabul-spy--extended-edition-commodore-64)

![Kabul Spy — Edição Estendida](telas/capa.png)

**Afeganistão, anos 1980.** O professor Paul Eisenstadt foi capturado pela KGB e está preso em algum lugar do país. Você é o agente encarregado de encontrá-lo e trazê-lo de volta.

Tudo começa na porta de um pequeno aeroporto no Paquistão, com uma pistola e algum dinheiro no bolso. Até Cabul você vai cruzar cidades, desertos, florestas, cavernas e postos militares, falar com quem cruzar o seu caminho e encontrar o seu contato, Hisrin. Examine tudo: quase nada está ali por acaso.

Versão de fã, feita do zero para o Commodore 64, da aventura gráfica de 1982 de Tim Wilson para o Apple II (Sirius Software).

- 115 locais, cada um com a sua tela em bitmap multicolorido
- Em português, com acentos, ou em inglês (pacotes separados), com um analisador de frases (PEGAR LAMPARINA, DAR DINHEIRO AO GUARDA)
- Cenas e quebra-cabeças novos, 470 pontos e três finais
- Música SID para cada região, vinhetas e efeitos sonoros
- Carregador rápido nos disquetes 1541 e gravação da partida
- C64 PAL e NTSC, sem expansões

| | |
|---|---|
| ![Terminal](telas/03_sala_001_terminal.png) | ![Bar Inferno](telas/06_sala_025_bar_inferno.png) |
| ![Igreja](telas/07_sala_031_igreja.png) | ![MiG](telas/09_sala_055_mig.png) |

## Download

Baixe em **[Releases](../../releases/latest)** ou na página do jogo no **[itch.io](https://asapreta.itch.io/kabul-spy-commodore-64)**:

- `kabulspy-c64-1.3-pt.zip`: em português
- `kabulspy-c64-1.3-en.zip`: em inglês

O pacote em português traz:

| Arquivo | Para quê |
|---|---|
| `discos/kabulspy.d81` | O jogo inteiro num disco só: emuladores, 1581, SD2IEC |
| `discos/kabulspy_lado1.d64` … `lado5.d64` | O jogo em 5 lados de disquete 1541, com carregador rápido |
| `discos/kabulspy_lado6.d64` | Disco de gravações (disquetes 1541) |
| `Manual.pdf`, `Etiquetas.pdf` | Manual do jogo e etiquetas para os disquetes |

## Como jogar

**No VICE:** arraste `kabulspy.d81` para a janela do x64sc (ou File › Smart attach › Autostart). Use o modo warp (Alt+W) durante as cargas.

**Com os disquetes 1541 (VICE ou C64 real):** deixe a emulação real do drive ligada no VICE, carregue o lado 1 com

    LOAD"*",8,1
    RUN

e, quando o jogo pedir "Insira o disco N", troque para o lado N e aperte uma tecla. Em disquetes reais: lados 1 e 2 no primeiro disquete, 3 e 4 no segundo, 5 e 6 (gravações) no terceiro. Funciona com o Epyx FastLoad.

**SD2IEC ou 1581:** use o `kabulspy.d81` (o carregador rápido dos .d64 precisa de um 1541 real ou emulado).

Depois da missão, aperte **I** para ver o resumo dos comandos ou **J** para jogar. `SALVAR` e `RESTAURAR` gravam e recuperam a partida; RUN/STOP liga e desliga o som. Testado no VICE (PAL e NTSC, 1541, 1541-II e Epyx FastLoad).

**Travou?** Digite AJUDA no jogo: em muitos lugares ele dá uma pista. Se ainda assim não sair do lugar, deixe um comentário na [página do itch.io](https://asapreta.itch.io/kabul-spy-commodore-64) pedindo a dica, ou a solução completa se preferir.

## Créditos

Direção de arte e roteiro da edição estendida: asapreta. Telas desenhadas com o ChatGPT. Programação, música e efeitos: Claude (Anthropic).
Carregador Bitfire © Tobias Bindhammer (BSD-3); compressão dali/salvador (Emmanuel Marty, zlib); rotina de música do GoatTracker 2 (Lasse Öörni). Avisos completos em [LICENCAS.txt](LICENCAS.txt).

Kabul Spy © 1982 Sirius Software, Inc. (jogo original de Tim Wilson). Esta é uma versão de fã, não oficial e sem fins lucrativos.

---

# Kabul Spy — Extended Edition (Commodore 64)

[Português](#kabul-spy--edição-estendida-commodore-64) · **English**

![Kabul Spy — Extended Edition](telas/en_cover.png)

**Afghanistan, the 1980s.** Professor Paul Eisenstadt has been captured by the KGB and is being held somewhere in the country. You are the agent sent to find him and bring him home.

It all begins at the door of a small airport in Pakistan, with a pistol and some money in your pocket. On the way to Kabul you will cross towns, deserts, forests, caves and military posts, talk to whoever crosses your path and meet your contact, Hisrin. Examine everything: almost nothing is there by chance.

A fan-made version, built from scratch for the Commodore 64, of Tim Wilson's 1982 graphic adventure for the Apple II (Sirius Software).

- 115 locations, each with its own multicolor bitmap screen
- In English or in Portuguese (separate packages), with a parser that understands phrases (PICK UP THE LAMP, GIVE MONEY TO THE GUARD)
- The room descriptions of the original game, plus new scenes and puzzles, 470 points and three endings
- SID music for every region, themes and sound effects
- A fast loader on the 1541 disks, and saved games
- PAL and NTSC C64s, no expansions

| | |
|---|---|
| ![Title screen](telas/en_01_title.png) | ![Terminal](telas/en_03_terminal.png) |

## Download (English)

Get it from **[Releases](../../releases/latest)** or from the game's page on **[itch.io](https://asapreta.itch.io/kabul-spy-commodore-64)**: `kabulspy-c64-1.3-en.zip` is the English version. It contains:

| File | What it is for |
|---|---|
| `disks/kabulspy-en.d81` | The whole game on one disk: emulators, 1581, SD2IEC |
| `disks/kabulspy-en_disk1.d64` … `disk5.d64` | The game on 5 sides of 1541 disks, with a fast loader |
| `disks/kabulspy-en_disk6.d64` | The disk for saved games (1541 disks) |
| `Manual.pdf`, `Labels.pdf` | The manual and labels for the floppies |

## How to play

**In VICE:** drag `kabulspy-en.d81` onto the x64sc window (or File › Smart attach › Autostart). Use warp mode (Alt+W) while it loads.

**With the 1541 disks (VICE or a real C64):** keep true drive emulation on in VICE, load disk 1 with

    LOAD"*",8,1
    RUN

and, when the game says "Insert disk N", change to disk N and press a key. On real floppies: disks 1 and 2 on the first one, 3 and 4 on the second, 5 and 6 (saved games) on the third.

**SD2IEC or 1581:** use `kabulspy-en.d81` (the fast loader on the .d64 disks needs a real or emulated 1541).

After the mission, press **I** for a summary of the commands or **P** to play. `SAVE` and `RESTORE` save the game and bring it back; RUN/STOP turns the sound on and off. The English version was tested in VICE.

**Stuck?** Type HELP in the game: in many places it gives you a hint. If you still can't get past it, leave a comment on the [itch.io page](https://asapreta.itch.io/kabul-spy-commodore-64) asking for the hint, or for the full solution if you prefer.

## Credits

Art direction and script of the extended edition: asapreta. Screens drawn with ChatGPT. Programming, music and effects: Claude (Anthropic).
Bitfire loader © Tobias Bindhammer (BSD-3); dali/salvador compression (Emmanuel Marty, zlib); GoatTracker 2 playroutine (Lasse Öörni). Full notices in [LICENSES.txt](LICENSES.txt).

Kabul Spy © 1982 Sirius Software, Inc. (original game by Tim Wilson). This is an unofficial, non-profit fan version.
