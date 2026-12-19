# VMIXCaster

Baixa clipe do YouTube e joga direto na lista do vMix. Também solta vinheta
de áudio e cartela entre um clipe e outro (modo rádio).

## Como funciona
- Uma extensão no Chrome/Brave/Edge manda o link do vídeo pro programa.
- O programa fica na bandeja do Windows, baixa com yt-dlp (720p ou 1080p)
  e coloca o vídeo no input do vMix pela API.
- Se o vMix estiver tocando, o clipe entra na fila. Se estiver parado, já fica pronto pro corte.
- Atalhos de teclado configuráveis (funciona com Stream Deck).
- Atualiza sozinho pelos Releases.

## Instalação
1. Baixe o `VMIXCaster.exe` em **Releases** e execute. Ele cria a pasta `C:\VMIXCaster`.
2. Baixe o `.zip` da extensão em **Releases** e extraia.
3. No navegador, abra `chrome://extensions`, ative o **Modo do desenvolvedor**,
   clique em **Carregar sem compactação** e escolha a pasta extraída.
4. Clique duas vezes no ícone do VMIXCaster na bandeja → **Configurações**,
   informe os números dos inputs do vMix e salve.

## Requisitos
- Windows 10 ou mais novo
- vMix com o Web Controller ligado
- Chrome, Brave ou Edge
