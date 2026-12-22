# Teleprompter

A free teleprompter for Windows, made for reading scripts while you record videos.
It works offline. In voice mode the text follows the words you read.

**[⬇ Download the latest version](https://github.com/flviops/teleprompter/releases/latest)** · [Português](#português)

![Main window](imagens/main-window.png)

![Pasted text after Prepare for reading](imagens/paste-text.png)

![Reading screen](imagens/reading.png)

## Features

- **Three ways to scroll**
  - **Fixed speed** in words per minute. You can also give a target length per chapter and the app sets the speed.
  - **By sound:** the text moves while you speak and stops when you are silent.
  - **By voice:** the text follows the words you read and goes back when you repeat a sentence. Speech recognition runs on your computer. Portuguese is included; English, Spanish, French and German are downloaded once, after you confirm.
- **Chapters**, with a silence countdown before you start and beeps that tell you when to be silent and when to speak.
- **Readable text:** you choose the font, size, line spacing, column width, colors and the height of the reading line.
- **Timer** on screen (T key), full screen (F11) and keyboard shortcuts. The black-screen button of presentation remotes (B or .) starts and pauses.
- **Interface** in English, Portuguese, Spanish, French and German.
- **Scripts:** open a `.txt` or `.md` file, or paste text. Each line is a sentence, `# Title` starts a chapter and `[PAUSE]` marks a long pause.
- **Prepare for reading:** paste an ordinary text (an article, a post) and one button turns it into short lines that are easier to read aloud. It splits long sentences and cleans up lists, links, emojis and hashtags. In Portuguese texts it also writes numbers, dates and amounts in words. It follows fixed rules, works offline and does not rewrite your text.

## Download and install

Go to **[Releases](https://github.com/flviops/teleprompter/releases/latest)** and download one of the two:

- **`Teleprompter-<version>-setup.exe`**: the installer. It installs for your user only and does not ask for administrator rights.
- **`Teleprompter-<version>-portable.zip`**: no installation. Unzip it anywhere, even on a USB stick, and run `Teleprompter.exe`.

**Windows warning.** The program is not digitally signed, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. Each release lists the SHA-256 of the files, so you can check that you got the original package.

Requirements: Windows 64-bit (tested on Windows 11). A microphone is needed only for the sound and voice modes.

## Privacy

Nothing leaves your computer. The app connects to the internet in one case only: to download a voice model for another language, after you confirm. The donation button opens PayPal in your browser only when you click it.

## Support the project

The Teleprompter is free and every feature works without paying. If it helps your recordings, you can make an optional donation:
**[Donate with PayPal](https://www.paypal.com/donate/?business=KS4RM7ZP3CCGA&no_recurring=0&currency_code=USD)**

## Terms

Free to use on any number of computers, including for commercial videos. You may share the original, unmodified package with its `legal` folder. You may not sell it or distribute modified copies. The source code is not public.
Full terms (in Portuguese): [legal/LICENCA.txt](legal/LICENCA.txt). Third-party components (Qt/PySide6 under LGPL, Vosk under Apache 2.0, and others): [legal/TERCEIROS.txt](legal/TERCEIROS.txt).

© 2026 Flávio P Silva.

---

## Português

Teleprompter gratuito para Windows, feito para ler roteiros enquanto você grava vídeos. Funciona sem internet. No modo por voz, o texto acompanha as palavras que você lê.

**[⬇ Baixe a versão mais recente](https://github.com/flviops/teleprompter/releases/latest)**: o instalador (`setup.exe`, não pede administrador) ou a versão portátil (`portable.zip`, é só descompactar e abrir).

- **Rolagem** em ritmo fixo (palavras por minuto ou duração-alvo), **por som** (anda enquanto você fala) ou **por voz** (segue as palavras lidas e volta quando você repete uma frase). O reconhecimento roda no seu computador. O português vem incluído; inglês, espanhol, francês e alemão são baixados uma vez, com confirmação.
- **Capítulos** com contagem de silêncio antes de começar e bipes que avisam quando ficar em silêncio e quando falar.
- **Texto legível**, com letra, cores e linha de leitura ajustáveis, temporizador (tecla T), tela cheia (F11) e atalhos. O botão de tela preta dos passadores de slides (B ou .) inicia e pausa.
- **Interface** em português, inglês, espanhol, francês e alemão.
- **Roteiro:** abre `.txt` e `.md`, ou aceita texto colado. Cada linha é uma frase, `# Título` começa um capítulo e `[PAUSA]` marca uma pausa longa.
- **Preparar para leitura:** cole um texto comum (artigo, post) e um botão o transforma em linhas curtas, mais fáceis de ler em voz alta. Ele divide frases longas, limpa listas, links, emojis e hashtags e, em português, escreve números, datas e valores por extenso. Segue regras fixas, funciona sem internet e não reescreve o texto.

**Aviso do Windows.** O programa não é assinado digitalmente, então o Windows pode mostrar *"O Windows protegeu o computador"*. Clique em **Mais informações → Executar assim mesmo**. Cada versão traz o SHA-256 dos arquivos, para você conferir que baixou o pacote original.

**Privacidade.** Nada sai do seu computador. A única conexão é o download do modelo de voz de outro idioma, e só depois que você confirma.

**Apoie o projeto.** O programa é gratuito e todos os recursos funcionam sem pagar. Se ele ajuda nas suas gravações, considere uma doação opcional: **[Doar pelo PayPal](https://www.paypal.com/donate/?business=KS4RM7ZP3CCGA&no_recurring=0&currency_code=USD)**.

**Termos.** Uso gratuito em quantos computadores quiser, inclusive para vídeos comerciais. Você pode repassar o pacote original, sem alteração e com a pasta `legal`. Não pode vender nem distribuir cópias alteradas. O código-fonte não é público. Termos completos em [legal/LICENCA.txt](legal/LICENCA.txt); componentes de terceiros em [legal/TERCEIROS.txt](legal/TERCEIROS.txt).
