# Kabul Spy — Edição Estendida (Commodore 64)

![Kabul Spy — Edição Estendida](telas/capa.png)

**Afeganistão, anos 1980.** O professor Paul Eisenstadt foi capturado pela KGB e está preso em algum lugar do país. Você é o agente encarregado de encontrá-lo e trazê-lo de volta.

Tudo começa na porta de um pequeno aeroporto no Paquistão, com uma pistola e algum dinheiro no bolso. Até Cabul você vai cruzar cidades, desertos, florestas, cavernas e postos militares, falar com quem cruzar o seu caminho e encontrar o seu contato, Hisrin. Examine tudo: quase nada está ali por acaso.

Versão de fã, feita do zero para o Commodore 64, da aventura gráfica de 1982 de Tim Wilson para o Apple II (Sirius Software).

- 115 locais, cada um com a sua tela em bitmap multicolorido
- Todo o texto em português, com acentos, e um analisador de frases (PEGAR LAMPARINA, DAR DINHEIRO AO GUARDA)
- Cenas e quebra-cabeças novos, 470 pontos e três finais
- Música SID para cada região, vinhetas e efeitos sonoros
- Carregador rápido nos disquetes 1541 e gravação da partida
- C64 PAL e NTSC, sem expansões

| | |
|---|---|
| ![Terminal](telas/03_sala_001_terminal.png) | ![Bar Inferno](telas/06_sala_025_bar_inferno.png) |
| ![Igreja](telas/07_sala_031_igreja.png) | ![MiG](telas/09_sala_055_mig.png) |

## Download

Baixe o `kabulspy-c64-1.2.2.zip` em **[Releases](../../releases/latest)** ou na página do jogo no **[itch.io](https://asapreta.itch.io/kabul-spy-commodore-64)**. O pacote traz:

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

### English

A fan-made, from-scratch Commodore 64 version of Tim Wilson's 1982 Apple II graphic adventure *Kabul Spy*: 115 locations with new multicolor screens, new scenes and puzzles, three endings, SID music and a 1541 fast loader. **The game text is in Portuguese.** Download the ZIP from [Releases](../../releases/latest) or [itch.io](https://asapreta.itch.io/kabul-spy-commodore-64); in VICE, just drag `kabulspy.d81` onto the window. Non-profit fan project.
